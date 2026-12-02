# 海康相机 Line1 结果 IO 迁移提示词

## 结论

当前项目打开相机时初始化 Line1，发信号时写 LineInverter=true，保持工位配置的脉宽，再写 false 复位。生产转线在置位成功后交接当前帧结果，并在处理下一帧前等待本工位复位。

## 适用场景

- 将现有 C# WinForms 工业视觉项目的海康相机结果 IO 迁移到另一个客户端。
- 使用支持对应节点和枚举值的海康 MVS 相机。目标型号、固件和接线需现场确认。

## 背景

相机通过物理输出端子发结果脉冲。PLC 通信另外写入翻转角度。当前项目的两种输出分别使用相机句柄和 Modbus 连接。

## 做法

将下面的提示词连同示例交给接收方。

```text
请在目标 C# WinForms 项目中迁移海康相机的检测结果 IO 输出，复用现有 MyCamera 封装、相机连接生命周期、配置和日志。

1. 每台相机打开后选择 Line1，按目标机型的节点表配置输出模式。参考项目使用 LineMode=8，并写 LineInverter=false 初始化。逐项检查 SDK 返回码，失败时记录相机、节点和十六进制错误码。确认 Line1 的实际有效极性和 PLC 接线。
2. 发送时使用对应工位的相机句柄，仅写 LineInverter=true，按配置异步保持指定时间，再在 finally 中写 false。参考项目脉宽默认 300 ms，范围 1～60000 ms。检查置位和复位的返回码，取消时仍尝试复位。每台相机独立管理并发，采用同路串行，或在允许重叠时使用代次防止旧延时关闭新输出。若 PLC 每次都需要独立边沿，同路须串行并保证接收端要求的无效间隔。
3. 手动按钮支持按工位发送。置位成功后若要显示 PLC 角度，先启动脉宽计时，再取已采样的缓存快照并异步投递界面。用户关窗与脉冲复位独立。
4. 自动转线复用当前帧的判定。合格且通过输出前复核时，先同步确认相机 IO 置位，再固定缓存角度、写本工位 PLC 翻转角度、存图和发布画面。复位可与结果交接并行，处理本工位下一帧前等待复位。置位失败停止当前帧结果输出，复位失败要报告并停止该工位。
5. 给出接入文件、短代码、SDK 错误处理和验证结果。离线覆盖置位失败、复位失败、取消、重复触发和两工位隔离。现场确认端子电平、有效边沿、实际脉宽和 PLC 能否稳定接收。
```

## 示例

以下片段展示初始化和单次脉冲的核心调用。放在相机适配层，调用方保证同一相机串行发送并在关闭前等待任务收尾。

```csharp
/// <summary>打开相机后初始化结果输出线路。</summary>
private static void ConfigureResultOutput(MyCamera camera)
{
    CheckIo(camera.MV_CC_SetEnumValueByString_NET("LineSelector", "Line1"), "选择 Line1");
    CheckIo(camera.MV_CC_SetEnumValue_NET("LineMode", 8), "设置输出模式");
    CheckIo(camera.MV_CC_SetBoolValue_NET("LineInverter", false), "初始化输出");
}

/// <summary>发送单次结果脉冲，由调用方保证同一相机串行发送。</summary>
private static async Task PulseResultAsync(MyCamera camera, int milliseconds, CancellationToken token)
{
    if (milliseconds < 1 || milliseconds > 60000)
        throw new ArgumentOutOfRangeException(nameof(milliseconds));

    token.ThrowIfCancellationRequested();
    CheckIo(camera.MV_CC_SetBoolValue_NET("LineInverter", true), "相机 IO 置位");
    try
    {
        await Task.Delay(milliseconds, token).ConfigureAwait(false);
    }
    finally
    {
        CheckIo(camera.MV_CC_SetBoolValue_NET("LineInverter", false), "相机 IO 复位");
    }
}

/// <summary>将 SDK 调用错误转换为带操作名称和错误码的异常。</summary>
private static void CheckIo(int result, string operation)
{
    if (result != MyCamera.MV_OK)
        throw new InvalidOperationException($"{operation}失败，SDK 错误码 0x{result:X8}。");
}
```

## 注意事项

- LineInverter 表示线路逻辑反相。实际端子电平和 PLC 有效极性取决于型号及接线。
- 参考项目的手动入口检查了置位返回码，复位调用的返回码未检查。生产转线入口检查两次写入。迁移示例统一检查两次。
- Task.Delay 的配置时间是软件等待时间。现场端子脉宽受 SDK 调用和系统调度影响。

## 来源与验证

- 来源：项目的 Form1.Connections.cs、Form1.cs、Form1.TurnRuntime.cs、Device/Inspection/TurnStationWorker.cs 和 Config/CameraIoSettings.cs。
- 适用环境：Windows、WinForms、.NET Framework 4.8 和项目内的海康 MVS MyCamera 封装。SDK 具体版本未核验。
- 验证情况：已对照生产源码；迁移示例未编译，实际端子波形、PLC 收信和目标相机兼容性未验证。
- 最后更新：2026-11-24。

