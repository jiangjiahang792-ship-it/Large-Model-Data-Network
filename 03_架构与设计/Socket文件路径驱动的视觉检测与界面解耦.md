# Socket 文件路径驱动的视觉检测与界面解耦

## 结论

当 Socket 只传本地图片路径时，应把“路径回填”“文件加载”“算法检测”“生产界面显示”拆成独立阶段。文件加载成功后就应显示生产图，算法失败只影响判定和叠加；参数调试页与生产流程必须调用同一个无界面算法核心。

## 适用场景

- 上位机通过 TCP/Socket 发送本机或共享目录中的点胶前后、检测前后等图像路径；
- WinForms 参数页负责离线调试，主页面负责实时生产显示；
- 不适用于协议直接传输完整图像字节且没有本地路径配置需求的场景。

## 背景

如果把路径控件刷新、图像加载、模板定位和检测判定绑成一个成功条件，缺少 ROI、模板失配或算法异常时，主页面连已经成功读取的生产图也看不到。若参数页和 Socket 流程各复制一套检测代码，后续调参和公式修复又会产生口径分叉。

## 做法

1. 协议解析成功后，先按工位或段号把点胶前后路径写入共享配置并持久化，再发出轻量路径更新事件；已打开的参数页只更新路径控件，不自动运行重算法。
2. 后台顺序队列加载两张图，验证尺寸一致后立即取得可显示的生产图所有权；检测服务使用已加载的深度数组直接相减，不重复读取磁盘。
3. 把预处理、识别、测量和公差判定抽成无界面核心；参数调试页和 Socket 正式流程共同调用。模板匹配、卡尺位姿变换作为生产检测服务的前置步骤。
4. 事件结果同时携带“文件是否加载成功”“算法是否完成”“OK/NG”“最终胶路线”。即使算法失败，也把生产图交给 UI，胶路线为空并返回明确 NG 原因。
5. 生产画布只消费业务最终叠加。卡尺范围、搜索边框、模板中心和诊断几何留在参数页；如需红绿着色，可传分段判定结果，但关闭其几何绘制。

## 示例

```csharp
public sealed class ProductionFrameResult
{
    public required DepthFrame AfterFrame { get; init; }
    public bool InspectionCompleted { get; init; }
    public bool IsOk { get; init; }
    public IReadOnlyList<IReadOnlyList<PointF>> Paths { get; init; }
        = Array.Empty<IReadOnlyList<PointF>>();
    public string Message { get; init; } = string.Empty;
}

// 路径先回填；参数页只刷新文本，不自动执行算法。
settings.SetSegmentImagePaths(segmentNumber, beforePath, afterPath);
settingsStore.Save(settings);

// 文件加载成功与算法成功分离。
DepthFrame before = await loader.LoadAsync(beforePath, token);
DepthFrame after = await loader.LoadAsync(afterPath, token);
InspectionResult inspection;
try
{
    inspection = inspectionService.Execute(before, after, settingsSnapshot, token);
}
catch (Exception exception)
{
    inspection = InspectionResult.Failure(exception.Message);
}

frameReady(new ProductionFrameResult
{
    AfterFrame = after,
    InspectionCompleted = inspection.Completed,
    IsOk = inspection.IsOk,
    Paths = inspection.Paths,
    Message = inspection.Message
});
```

## 注意事项

- 后台执行前要深复制 ROI、模板和搜索参数，不能枚举 UI 正在编辑的集合；
- 后台算法不得读取正在由 WinForms 绘制的位图，应使用不可变像素数组或独立快照；
- 图像帧所有权必须明确：事件无人订阅时由生产者释放，交给 UI 后由图像控件替换旧帧时释放；
- 调试通信可固定回 OK，但正式模式必须使用真实算法判定，并保留缺少卡尺、缺少模板和识别失败的具体原因；
- 协议中的“渲染图输出路径”必须接到实际归档服务，不是收图目录。主画面和存图复用同一帧有效实测汇总、真实胶路线与判定；在后台移交图像所有权前完成渲染，不能截取可缩放的 UI。缺测显示占位，已检出的零条与未完成检测要区分；通信调试 OK 不能改变归档判定。
- 需要在应答前保证图已落盘时，在工作线程写同目录临时文件后原子发布，保护原图及历史结果；归档异常与算法 OK/NG 分开记录，不能用“检测成功”掩盖存图失败。现场验收应重开图像核对内容，并测不可写目录及路径留空的行为。
- 若生产应答仅要求归档任务入队，交接本帧只读像素与已标定的测量快照，由独立有界消费者重建位图、编码并写入报表。入队失败即时报告，后台写入失败单独记录。正常关闭先停止生产，再排空已受理归档。用门闩阻塞编码器，验证下一帧仍可入队，释放原帧后仍能保存。
- 外部路径可能含中文、空格和括号，协议解析、完整路径归一化和客户端权限都要单独验证。

## 来源与验证

- 来源：工业 3D 点胶 WinForms 项目实践；
- 适用版本或环境：.NET 8、WinForms、TCP 服务端、本地 TIFF 深度图；
- 验证情况：已通过 Debug/Release x64 构建、发布版无界面自测，并用真实点胶前后 TIFF 和已保存卡尺完成模板修正、差分及胶路识别；
- 渲染回归：合成数据验证左右角标、路径像素、独立标定汇总与缺测；发布版双端本机回环验证文件名、目录、缺省目录和存图失败。跨机共享目录权限未验证。
- 异步归档验收覆盖阻塞写盘、原帧释放、退出排空、日报占用和双端三段回环。
- 最后更新：2026-12-24。
