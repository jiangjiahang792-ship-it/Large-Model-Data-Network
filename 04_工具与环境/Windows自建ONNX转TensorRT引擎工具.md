# Windows 自建 ONNX 转 TensorRT 引擎工具

## 结论

在 Windows 上把 YOLO 的 `.onnx` 转成 `.engine`，**不要指望 pip 装 TensorRT**（PyPI 只有 Linux 轮子或空壳包），
正确做法是：用机器上已有的 TensorRT 8.6 运行库 + 官方头文件，**自己编译一个几十行的 CLI 转换器**。
NVIDIA 自带的 `trtexec.exe` 在部分机器上会被安全软件限制写盘（构建成功但存不下文件），且路径不支持中文，
不适合做成产品化工具。

## 适用场景

- 现场机器是 NVIDIA 显卡，要用 TensorRT 跑 YOLO，追求比 ONNX Runtime 更快；
- 需要批量/脚本化地把训练产物转成引擎（GUI 工具没法自动化）；
- 训练目录、模型路径含中文。

不适用：Linux 服务器（直接用官方 TensorRT 包更省事）、纯 CPU 现场（走 OpenVINO 即可）。

## 背景

- TensorRT 只提供 C++ 接口，Windows 上的 Python 绑定要装完整的 SDK，且只支持到较老的 Python 版本；
- 公司现成的 GUI 转换工具没有命令行参数，无法被平台或脚本调用；
- `trtexec.exe` 实测出现过「引擎构建完成、`Saving engine to file failed`、连 `--exportTimes` 的 JSON 都写不出来」，
  换目录、换磁盘、换模型（哪怕 1 层卷积）都复现，说明是该二进制被单独限制，不是模型或系统问题；
- `trtexec` 用窄字符 API 打开文件，中文路径直接失败。

## 做法

1. **准备三样东西**：TensorRT 8.6 的 `lib`（`nvinfer.dll`、`nvonnxparser.dll` 及导入库 `.lib`）、CUDA 12.x 的
   `include` 与 `lib\x64`（`cudart.lib`）、Visual Studio 2022 的 C++ 工具链。
2. **补头文件**：运行库里通常只有 DLL 没有头文件，从官方仓库取**同版本**头文件放进 `include\`：
   `NvInfer.h`、`NvInferRuntime.h`、`NvInferRuntimeBase.h`、`NvInferRuntimeCommon.h`、`NvInferRuntimePlugin.h`、
   `NvInferVersion.h`、`NvInferLegacyDims.h`、`NvInferImpl.h`、`NvInferPlugin.h`、`NvInferPluginUtils.h`、`NvOnnxParser.h`。
   版本必须和 DLL 对齐，否则序列化/反序列化会出诡异问题。
3. **写 CLI**：`wmain` 收参 → 读 ONNX 字节 → `createInferBuilder` / `createNetworkV2(kEXPLICIT_BATCH)` →
   `createParser` → `buildSerializedNetwork` → 自己用宽字符写文件 → 可选反序列化空跑自检。
4. **编译脚本必须纯 ASCII**：`cmd.exe` 按系统 OEM 代码页读 `.bat`，文件里写 UTF-8 中文会把脚本拆坏
   （实测报 `'etlocal' is not recognized`）。
5. **运行前让系统找到 DLL**：把 TensorRT 的 `lib` 目录加进 `PATH`，或把 DLL 复制到 exe 同目录做成绿色包。

## 示例

核心流程（C++，TensorRT 8.6）：

```cpp
nvinfer1::IBuilder* builder = nvinfer1::createInferBuilder(logger);
auto* network = builder->createNetworkV2(1U << static_cast<uint32_t>(nvinfer1::NetworkDefinitionCreationFlag::kEXPLICIT_BATCH));
auto* parser = nvonnxparser::createParser(*network, logger);

std::vector<char> bytes = readAllBytes(onnxPath);          // 自己读文件，支持中文路径
parser->parse(bytes.data(), bytes.size());                  // 喂内存，不调 parseFromFile

auto* config = builder->createBuilderConfig();
config->setMemoryPoolLimit(nvinfer1::MemoryPoolType::kWORKSPACE, 2048ULL * 1024 * 1024);
config->setFlag(nvinfer1::BuilderFlag::kFP16);              // 需要半精度才加

nvinfer1::IHostMemory* serialized = builder->buildSerializedNetwork(*network, *config);
writeAllBytes(enginePath, serialized->data(), serialized->size());   // 宽字符路径自己写
```

自检（证明这台机器真能加载）：

```cpp
auto* runtime = nvinfer1::createInferRuntime(logger);
auto* engine = runtime->deserializeCudaEngine(blob.data(), blob.size());
auto* context = engine->createExecutionContext();
context->setTensorAddress(name, devicePtr);   // 全 0 显存
context->enqueueV3(stream);
```

编译（`cl` 关键参数）：

```bat
cl /nologo /std:c++17 /EHsc /O2 /MD /utf-8 /W3 ^
   /I"include" /I"%CUDA_ROOT%\include" src\onnx2engine.cpp ^
   /Fe"bin\onnx2engine.exe" ^
   /link /LIBPATH:"%TRT_LIB%" /LIBPATH:"%CUDA_ROOT%\lib\x64" nvinfer.lib nvonnxparser.lib cudart.lib
```

## 注意事项

- **引擎与机器强绑定**：GPU 架构（sm 值）、TensorRT 版本、CUDA、驱动、输入尺寸任一变化都必须重编，不能跨机器拷贝；
- **必须做数值验证，不能只做"能加载"自检**：给转换器加一个 `--run-input/--run-output`（读 float32 原始张量、写输出张量），
  再用同一个张量分别喂 ONNX Runtime 和引擎，比对原始输出并各自解码成检测框。
  实测 yolov8n@640 FP16：检出数量与类别完全一致，框坐标最大差 0.07 px，分数最大差 0.0006；
- **构建很慢**：yolov8n@640 在 RTX 4060 上约 5 分钟，属正常（在搜索优化策略），不是推理耗时；
- **两条常见警告都不用处理**：`ONNX model has been generated with INT64 weights`（形状常量转 INT32，不碰权重）；
  `subnormal FP16 values`（个别极小权重被压成 0，实测 300 万权重里只有个位数，占比 0.0002%）；
- 想要数值最稳就用 FP32 构建（不传 fp16 标志），代价是引擎约翻倍、推理慢 1.5 倍左右；
- 退出码要分级（参数/读文件/解析/构建/保存/自检），方便上层脚本判定，不要靠解析日志文本。

## 来源与验证

- 来源：项目实践（为自研训练平台补转换工具），TensorRT 8.6.1.6 + CUDA 12.2 + VS2022。
- 验证情况：已验证——在 RTX 4060 Laptop 上把 248 层 YOLOv8 模型转成 FP16 引擎（9~12 MB），
  反序列化 + 空跑自检通过；中文路径读写正常；同一台机器上 `trtexec` 无法落盘而自研 exe 正常，
  说明限制是二进制级别的，不是系统级。
- 未验证：动态 batch / 多 profile、TensorRT 10.x、跨显卡引擎迁移。
- 最后更新：2026-12-02。
