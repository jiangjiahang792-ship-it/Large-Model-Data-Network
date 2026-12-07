# 方案加载后的AI模型分阶段预热

## 结论

AI模型完成 `Init` 不代表首轮生产推理已就绪；方案加载后应在运行门禁内，用符合输入尺寸的虚拟图直接执行一次底层推理。普通逻辑、绘制和显示节点也可能存在首次 JIT 和转换运行时开销，应预编译已启用节点的执行入口和 async 状态机，但不得真正调用完整业务节点来“跑一遍”。

## 适用场景

- WinForms、工业视觉客户端在方案或配方加载后自动恢复 AI 节点；
- CUDA、TensorRT、OpenVINO 或独立原生 DLL 首轮推理会产生显存分配、执行计划和算子缓存开销；
- 不适用于必须依赖真实工件内容才能完成的业务学习或标定。

## 背景

模型文件已读取、句柄已创建时，第一张生产图仍可能承担 JIT、GPU 上下文初始化、显存申请、TensorRT 执行上下文和预处理缓存建立等开销。如果用完整节点执行预热，又可能误读 PLC、发送 IO、修改计数、触发自动学习或覆盖界面结果。

## 做法

1. 定义节点运行时预加载接口，由节点报告是否已配置、所属预热阶段及预热方法；
2. 方案恢复后只扫描已启用流程和已启用节点，组合模块内部流程也要递归扫描；
3. 按原生依赖隔离要求执行“前置运行时预热 -> 主 AI 模型加载 -> 主 AI 首轮推理预热”；
4. 预热图使用模型输入尺寸的三通道黑图，直接调用 DET、OBB、SEG、POSE 或 CLS 底层推理入口；
5. GPU 模型按节点顺序逐个预热，避免并行初始化造成显存峰值和 native 依赖竞争；
6. 记录模型加载耗时、预热推理耗时和首轮生产耗时，分开判断冷启动改善效果。
7. 对所有已启用节点的 `Run` 入口使用 `RuntimeHelpers.PrepareMethod`；async 方法还需根据 `AsyncStateMachineAttribute` 预编译真正承载方法体的 `MoveNext`；
8. 允许节点显式声明纯计算辅助类一并预编译；图像显示可用小尺寸虚拟图预热 `Mat -> Bitmap` 转换，但不得发布 UI 事件。

## 示例

```csharp
public interface INodeRuntimePreloader
{
    NodeRuntimePreloadStage RuntimePreloadStage { get; }
    bool HasSavedRuntimeConfiguration { get; }
    Task PreloadSavedRuntimeAsync();
}

private static void Warmup(IInferenceHandle handle, int inputSize)
{
    using var image = new Mat(inputSize, inputSize, MatType.CV_8UC3, Scalar.Black);
    handle.Infer(image); // 只调底层推理，不调整个业务节点。
}
```

## 注意事项

- 不得调用完整 `Node.Run()` 作为预热，否则可能产生 PLC/Modbus、IO、存图、计数、自动学习和结果发布副作用；
- 预热要在“禁止流程运行”门禁内完成，避免模型句柄被生产推理并发使用；
- 虚拟图只能消除与内容无关的运行时冷启动，不能代替真实图像的结果解析和客户端性能验收；
- 只预编译 async 入口方法不够，必须找到状态机 `MoveNext`；否则首次 `await` 执行仍会承担主要 JIT 开销；
- JIT 预编译不会自动填充按真实数据类型生成的反射访问器缓存；此类缓存如无法在无副作用前提下预建，仍需通过现场首轮分段日志继续识别；
- 单个节点预热失败应记录流程、节点、模型路径和异常，并阻止误以为已就绪的自动运行。

## 来源与验证

- 来源：工业视觉 WinForms 项目的 TDAI、大模型和无监督节点方案加载实践；
- 适用版本或环境：.NET Framework 4.8、OpenCvSharp、OpenVINO/TensorRT 类原生推理运行时；
- 验证情况：日志已确认多条件、ROI绘制、图像显示和整流程存在明显首轮耗时差；两阶段AI顺序、五类推理入口、通用节点JIT与图像转换契约测试及 `Release|x64` 独立完整构建已验证；新预热器的现场首轮耗时改善未验证；
- 最后更新：2026-12-07。
