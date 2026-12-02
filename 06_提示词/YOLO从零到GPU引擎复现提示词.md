# YOLO 训练到 GPU 引擎：换机复现提示词

## 用途

换电脑（或换 AI 工具）后，把「Windows 上搭 YOLO 训练环境 → 导出 ONNX/OpenVINO → 自建 TensorRT 引擎转换器 → 验证推理」
这一整套 1:1 复现出来。把下面【提示词正文】整段贴给 AI，再按【人工步骤】逐步验收。

## 提示词正文

```text
请在一台 Windows 10/11 x64 上，从零复现「YOLO 训练 + 多格式导出 + TensorRT 引擎转换」的整套环境，
要求每一步可验证、失败能定位。已知条件与硬性约束如下：

【硬件】NVIDIA 显卡（GTX 750 / RTX 3050 / 3060 / 4050 / 4060 / 5050 / 5060 / 5090 中的任意一块）。
【禁止】不要用 pip 安装 tensorrt（Windows 上没有可用的轮子）；不要修改 ultralytics 源码；
        不要把 trtexec.exe 当成产品化方案（部分机器上它构建成功但无法落盘，且不支持中文路径）。

【步骤与验收】
1. 虚拟环境：创建 .venv（Python 3.12 64 位），与系统 Python 隔离。验收：python -V 输出 3.12。
2. 装 CUDA 版 torch：从国内镜像索引装 cuXXX 轮子（不能用 PyPI 默认包，那是 CPU 版）；
   若下载中断导致 hash 不一致，改用多连接分段下载 + sha256 校验后再装本地文件。
   验收：torch.cuda.is_available() 为 True，且 1024x1024 矩阵乘法能跑通（不能只看 is_available）。
3. 装 ultralytics：editable 安装源码目录（pip install -e），验收：能 import 且版本号与源码 __version__ 一致。
4. 训练：用一份真实数据（几百张以上）跑通训练，产出 best.pt；记录显存峰值与每轮耗时。
   验收：mAP 有合理数值，runs 目录下有 results.png / confusion_matrix.png / weights/best.pt。
5. 导出：best.pt → best.onnx（带 simplify）与 OpenVINO IR（fp16）。
   验收：onnxruntime 原生加载 .onnx 能推理，结果与 .pt 一致（同一张图类别数量与框坐标差 ≤1 px）。
6. 引擎：用机器上已有的 TensorRT 8.6 运行库 + 官方同版本头文件，写一个 C++ CLI 转换器
   （读 ONNX 字节后 parser->parse(buffer)，宽字符路径写文件，支持 --fp16/--workspace/--shapes/--check）。
   验收：生成的 .engine 能被反序列化并空跑成功；输入输出张量与 ONNX 一致。
7. 文档：把每步命令、耗时、坑写成 Markdown，含退出码定义与回滚方法。

【已知坑（请直接在实现里规避）】
- 中文路径：OpenCV 的 imread 在 Windows 上读不了中文路径（返回 null），统一用 np.fromfile + imdecode；
  TensorRT 的 parseFromFile 同理，改为读内存后 parse。
- .bat 脚本必须纯 ASCII，UTF-8 中文会被 cmd 的 OEM 代码页拆坏。
- ONNX 导出的 INT64 权重警告、FP16 subnormal 权重警告都可忽略，不要花时间处理。
- 引擎与 GPU 架构/TRT 版本/驱动/输入尺寸绑定，交付时发 ONNX，让现场本机生成引擎。
- ultralytics 是 AGPL-3.0：内部使用不受限，对外分发平台前必须处理许可。

【输出要求】先给一份分步计划（含每步验收命令），我确认后再执行；每完成一步汇报实测数据。
```

## 人工步骤（配合上面的提示词）

| 步 | 做什么 | 通过标准 |
| --- | --- | --- |
| 0 | 查看显卡与驱动（`nvidia-smi`），确认算力是否在 torch 编译列表里 | 显卡型号、显存、驱动版本有记录 |
| 1 | 建虚拟环境、装 CUDA 版 torch | `cuda True` + 矩阵乘法通过 |
| 2 | editable 装 ultralytics | 版本号一致，`python scripts/check_env.py` 无错误 |
| 3 | 真实数据训练一次 | 有 `best.pt`、`results.png`，mAP 合理 |
| 4 | 导出 ONNX / OpenVINO 并用原生运行时验证 | 两条路径检测结果一致 |
| 5 | 编译自建转换器，转出 engine 并自检 | 退出码 0，反序列化通过 |
| 6 | 把命令、耗时、坑写进项目文档 | 别人照文档能重做 |

## 注意事项

- 训练与界面要**分进程**：界面进程不要 import torch，否则整台机器被钉死在一个 CUDA 版本上；
- 30 系以上才用 FP16 训练/构建；GTX 750（sm_50）不具备现代训练条件，只能 CPU/OpenVINO 推理；
- 别把「一次跑通」当成完成：至少用一份真实数据（本项目用的是工业端子压接图）验证过才算。

## 来源与验证

- 来源：项目实践（YOLOv8 训练 + ONNX/OpenVINO/TRT 三路导出），2026-12 在 RTX 4060 Laptop 上完整走通。
- 验证情况：已验证——训练、ONNX 导出与原生推理、OpenVINO 导出与推理、自建转换器生成 FP16 引擎并自检通过；
  摄像头实时、TensorRT 端到端检测比对、50 系显卡未验证。
- 最后更新：2026-12-02。
