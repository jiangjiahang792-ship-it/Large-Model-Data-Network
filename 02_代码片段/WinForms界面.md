# WinForms 界面片段

> 完整规范见 [CSharp开发规范](../01_代码规范/CSharp开发规范.md) 第 8、9 节。

## 1. 设计器文件骨架

**解决什么问题**：让所有布局控件都出现在 Visual Studio 设计器里，避免界面只能靠手写坐标维护。

**要点**：

- 窗体拆成 `FormMain.cs`（业务逻辑）和 `FormMain.Designer.cs`（控件声明、`InitializeComponent`）。
- 控件字段、`new`、属性赋值、`Controls.Add`、事件 `+=` 全部放在 `.Designer.cs`。
- `.Designer.cs` 里不写循环、条件、LINQ、lambda 和自定义方法调用，否则设计器可能打不开。

```csharp
// FormMain.Designer.cs（片段，省略其余控件）
partial class FormMain
{
    /// <summary>
    /// 设计器组件容器。
    /// </summary>
    private System.ComponentModel.IContainer components = null;

    /// <summary>
    /// 开始检测按钮。
    /// </summary>
    private System.Windows.Forms.Button btnStart;

    /// <summary>
    /// 模型路径输入框。
    /// </summary>
    private System.Windows.Forms.TextBox txtModelPath;

    /// <summary>
    /// 状态显示标签。
    /// </summary>
    private System.Windows.Forms.Label lblStatus;

    /// <summary>
    /// 释放设计器资源。
    /// </summary>
    protected override void Dispose(bool disposing)
    {
        if (disposing && (components != null))
        {
            components.Dispose();
        }

        base.Dispose(disposing);
    }

    /// <summary>
    /// 初始化界面控件；本方法由设计器维护，不放业务逻辑。
    /// </summary>
    private void InitializeComponent()
    {
        this.btnStart = new System.Windows.Forms.Button();
        this.txtModelPath = new System.Windows.Forms.TextBox();
        this.lblStatus = new System.Windows.Forms.Label();
        this.SuspendLayout();
        //
        // btnStart
        //
        this.btnStart.Location = new System.Drawing.Point(12, 12);
        this.btnStart.Name = "btnStart";
        this.btnStart.Size = new System.Drawing.Size(100, 30);
        this.btnStart.TabIndex = 0;
        this.btnStart.Text = "开始检测";
        this.btnStart.UseVisualStyleBackColor = true;
        this.btnStart.Click += new System.EventHandler(this.btnStart_Click);
        //
        // txtModelPath
        //
        this.txtModelPath.Location = new System.Drawing.Point(12, 56);
        this.txtModelPath.Name = "txtModelPath";
        this.txtModelPath.Size = new System.Drawing.Size(400, 23);
        this.txtModelPath.TabIndex = 1;
        //
        // lblStatus
        //
        this.lblStatus.AutoSize = true;
        this.lblStatus.Location = new System.Drawing.Point(12, 92);
        this.lblStatus.Name = "lblStatus";
        this.lblStatus.TabIndex = 2;
        this.lblStatus.Text = "就绪";
        //
        // FormMain
        //
        this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Dpi;
        this.ClientSize = new System.Drawing.Size(800, 450);
        this.Controls.Add(this.btnStart);
        this.Controls.Add(this.txtModelPath);
        this.Controls.Add(this.lblStatus);
        this.MinimumSize = new System.Drawing.Size(640, 360);
        this.Name = "FormMain";
        this.Text = "YOLO 检测";
        this.ResumeLayout(false);
        this.PerformLayout();
    }
}
```

**注意**：只有确实无法静态设计的动态控件（按数据生成的行、动态图表）才允许在运行时创建，并写注释说明原因。

## 2. 后台线程安全更新界面

**解决什么问题**：推理、采集、文件读写都在后台线程，直接改控件会抛跨线程异常或访问已释放对象。

```csharp
/// <summary>
/// 后台线程收到一帧结果后，安全地刷新界面。
/// </summary>
/// <param name="frame">一帧检测结果，调用方保留所有权。</param>
private void OnFrameReady(FrameResult frame)
{
    // 窗体已关闭或句柄未创建时直接丢弃，避免访问已释放控件。
    if (IsDisposed || !IsHandleCreated)
    {
        return;
    }

    // 非 UI 线程时切回 UI 线程；使用 BeginInvoke 避免阻塞采集线程。
    if (InvokeRequired)
    {
        BeginInvoke(new Action<FrameResult>(OnFrameReady), frame);
        return;
    }

    lblStatus.Text = I18n.T("已处理 {0} 帧").Replace("{0}", frame.Index.ToString());
}
```

**注意**：关闭窗体时要先取消后台任务，再释放资源，防止回调落在已释放的控件上。

## 3. 应用当前语言

**解决什么问题**：切换语言后统一刷新窗体文本，避免逐处手改。

```csharp
/// <summary>
/// 把当前语言应用到本窗体的所有可见文本。
/// </summary>
private void ApplyLanguage()
{
    Text = I18n.T("YOLO 检测");
    btnStart.Text = I18n.T("开始检测");
    txtModelPath.PlaceholderText = I18n.T("请选择模型文件");
    lblStatus.Text = I18n.T("就绪");
}
```

**注意**：

- 所有用户可见文本都必须经过 `I18n.T`，键使用中文；设计器里的 `Text` 只作为默认中文兜底。
- `PlaceholderText` 需要 .NET 6 及以上；.NET Framework 4.8 请改用旁边的提示标签。

## 4. 非模态参数工具窗与临时叠加生命周期

**解决什么问题**：双击图像测量结果进入参数设置时，模态对话框会锁住后方画布，用户无法一边缩放、平移图像一边核对测量 ROI；工具窗关闭后还容易残留旧叠加。

**适用场景**：.NET WinForms 图像测量、视觉调参、波形或标注工具；主画布需要在参数窗打开期间继续交互。

```csharp
// 主窗体业务逻辑片段：控件仍应放在各自 Designer.cs。
private MeasurementToolForm? _measurementToolForm;

private void OpenMeasurementTool(MeasurementResult result)
{
    CloseMeasurementTool();
    MeasurementToolForm form = new(result);
    _measurementToolForm = form;
    form.ParametersApplied += measurementToolForm_ParametersApplied;
    form.FormClosed += measurementToolForm_FormClosed;
    imageCanvas.ShowMeasurementOverlay(result.StableKey);
    form.Show(this); // 非模态；禁止改回 ShowDialog。
    form.Activate();
}

private void measurementToolForm_FormClosed(object? sender, FormClosedEventArgs e)
{
    if (sender is MeasurementToolForm form)
    {
        form.ParametersApplied -= measurementToolForm_ParametersApplied;
        form.FormClosed -= measurementToolForm_FormClosed;
    }

    _measurementToolForm = null;
    imageCanvas.HideMeasurementOverlay();
}

private void CloseMeasurementTool()
{
    if (_measurementToolForm is { IsDisposed: false } form)
    {
        form.Close();
        return;
    }

    _measurementToolForm = null;
    imageCanvas.HideMeasurementOverlay();
}
```

**使用说明**：

1. 工具窗使用 `Show(owner)`，并设置 `ShowInTaskbar = false`、`FormBorderStyle = SizableToolWindow`；不要设置 `DialogResult`、`AcceptButton` 或 `CancelButton` 来驱动关闭。
2. “应用”事件只保存参数和重判缓存测量；图像算法较重时不要因公差变化重新跑完整识别。
3. 当前测量项的临时 ROI 由主画布持有，工具窗只发事件，不直接操作算法对象。
4. 切换工位/段号、重新加载图像、重新执行算法、编辑 ROI 和关闭主窗体时，统一调用 `CloseMeasurementTool()`。
5. 常态分段显示与工具窗临时测量叠加使用两个独立状态，关闭工具窗只清理临时叠加，不能误删常态结果。

**注意**：同一时间只保留一个工具窗；若允许多个窗体并存，必须为每个窗体绑定不可变结果快照，不能共用会被下一次检测覆盖的缓存引用。

**来源与验证**：

- 来源：工业视觉分段胶路公差调参交互。
- 适用版本或环境：.NET 8 WinForms；模式同样适用于 .NET Framework WinForms。
- 验证情况：Debug/Release 构建、无界面回归和发布版自测已验证；真实鼠标缩放和平移联动因现场操作中止，标记为未验证。
- 最后更新：2026-12-21。

## 5. 多画布同步缩放下的鼠标十字光标

**解决什么问题**：多张亮度图、差分图和深度图同步缩放、平移时，鼠标只位于其中一个画布，其他画布仍需标出同一个原图像素位置；同时要明显区分当前鼠标所在画布，便于逐图核对结构和 Z 值。

**适用场景**：尺寸一致、共享原图坐标系的多张工业视觉对照图；各画布可以具有独立控件尺寸，但显示的是同一像素坐标范围。

```csharp
// 画布内部只保存原图坐标，禁止保存来源画布的控件坐标。
private PointF? _synchronizedCursorImagePoint;
private bool _isSynchronizedCursorActive;

public void SetSynchronizedCursor(PointF? imagePoint, bool isActiveSource)
{
    PointF? validPoint = imagePoint.HasValue && IsInsideImage(imagePoint.Value)
        ? imagePoint
        : null;
    Rectangle oldBounds = GetCursorBounds(_synchronizedCursorImagePoint);
    Rectangle newBounds = GetCursorBounds(validPoint);
    _synchronizedCursorImagePoint = validPoint;
    _isSynchronizedCursorActive = validPoint.HasValue && isActiveSource;
    if (!oldBounds.IsEmpty) Invalidate(oldBounds);
    if (!newBounds.IsEmpty) Invalidate(newBounds);
}

private void DrawSynchronizedCursor(Graphics graphics, float scale, PointF origin)
{
    if (!_synchronizedCursorImagePoint.HasValue)
    {
        return;
    }

    PointF center = ImageToClient(_synchronizedCursorImagePoint.Value, scale, origin);
    float dpiScale = Math.Max(1F, DeviceDpi / 96F);
    float armLength = (_isSynchronizedCursorActive ? 24F : 16F) * dpiScale;
    using Pen outlinePen = new(Color.Black, (_isSynchronizedCursorActive ? 5F : 4F) * dpiScale);
    using Pen cursorPen = new(Color.FromArgb(255, 145, 0), (_isSynchronizedCursorActive ? 3F : 2F) * dpiScale);
    graphics.DrawLine(outlinePen, center.X - armLength, center.Y, center.X + armLength, center.Y);
    graphics.DrawLine(outlinePen, center.X, center.Y - armLength, center.X, center.Y + armLength);
    graphics.DrawLine(cursorPen, center.X - armLength, center.Y, center.X + armLength, center.Y);
    graphics.DrawLine(cursorPen, center.X, center.Y - armLength, center.X, center.Y + armLength);
}

private void previewCanvas_MouseMove(object? sender, MouseEventArgs e)
{
    if (sender is not ZoomableImageCanvas source ||
        !source.TryGetImagePixel(e.Location, out Point pixel))
    {
        SetAllCursors(null);
        return;
    }

    // 使用像素中心，使所有图在相同整数像素上视觉对齐；来源画布使用大号样式。
    SetAllCursors(source, new PointF(pixel.X + 0.5F, pixel.Y + 0.5F));
}
```

**注意**：

1. 鼠标位置必须先由来源画布从控件坐标转换为原图坐标，再由每个目标画布分别转换回自身控件坐标；禁止直接复制 `MouseEventArgs.Location`。
2. 十字光标属于临时叠加层，不得固化到 Bitmap，否则离开画布、缩放和平移后会残留，并污染算法输入或保存图。
3. 十字臂长和线宽使用固定屏幕像素，图像坐标只决定中心位置；高 DPI 下应乘 `DeviceDpi / 96F`。
4. 鼠标位于图像外的黑色留白时应清空光标；从一个画布移动到另一个画布时，可检查系统鼠标是否仍位于任一画布客户区，避免不必要闪烁。
5. `MouseMove` 只更新内存状态，禁止写日志、保存配置或触发图像算法。高分辨率图像不能每次调用无参数 `Invalidate()` 整幅重绘；应合并十字旧位置和新位置的小矩形，一次执行局部刷新。
6. 当前鼠标所在画布建议使用大号橙色十字，其他画布使用稍小的同色十字；统一增加黑色描边，复杂灰度背景下仍能识别来源画布和同步位置。
7. 多画布集合应统一循环同步视图和光标，禁止为三张、五张图分别复制事件逻辑；新增画布时只需加入集合并绑定同一事件入口。
8. 画布存在胶路、边框、测量箭头和文字时，仅用 `ClipRectangle` 裁剪原图仍不够，因为复杂叠加方法可能继续被逐次遍历。应缓存不含鼠标十字的静态图层，光标移动时只从缓存恢复局部并绘制动态十字；图像、缩放、平移或业务叠加变化时才重建缓存。
9. 固定屏幕尺寸的提示框和箭头标签必须按完整 `ClientRectangle` 计算布局，禁止使用 `Graphics.VisibleClipBounds` 作为画布范围；局部刷新时它只是当前几十像素的无效区，会导致标签跳动和残影。
10. 回归测试除验证原图坐标和越界清理外，还应检查橙色实际像素、旧位置擦除，并给静态缓存重建计数，断言连续光标移动不会重复重建复杂叠加。

**来源与验证**：

- 来源：三维点胶参数页五画布同步定位。
- 适用版本或环境：.NET 8 WinForms；同样适用于 .NET Framework WinForms。
- 验证情况：Debug/Release x64 构建、五画布结构、同步坐标状态、活动画布橙色像素、越界清除、旧位置擦除、静态层缓存复用、固定发布版自测和真实三段四图后台 Socket 联调通过；真实参数窗口修复后的五画布鼠标手感需要人工复核，标记为未验证。
- 最后更新：2026-12-24。

## 6. 测量极值驱动多画布同步定位

**解决什么问题**：公差窗口只显示最小值和最大值数字时，无法快速确认算法取值位置是否正确；需要从表格按钮直接跳转到对应极值截面，并让多张亮度图、差分图和深度图保持同一观察位置。

**适用场景**：测量结果已经保存极值几何，多画布共享原图坐标系，并已有统一视图同步与动态光标接口的 WinForms 工业视觉调参界面。

```csharp
public bool FocusImagePointAtMaximumZoom(PointF imagePoint)
{
    if (_image == null || !IsInsideImage(imagePoint))
    {
        return false;
    }

    _zoomFactor = MaximumZoomFactor;
    float scale = GetDisplayScale();
    PointF centeredOrigin = GetCenteredImageOrigin(scale);
    PointF clientCenter = new(ClientSize.Width / 2F, ClientSize.Height / 2F);
    _panOffset = new PointF(
        clientCenter.X - centeredOrigin.X - imagePoint.X * scale,
        clientCenter.Y - centeredOrigin.Y - imagePoint.Y * scale);
    Invalidate();
    ViewChanged?.Invoke(this, EventArgs.Empty);
    return true;
}

private void LocateExtreme(PointF startPoint, PointF endPoint)
{
    PointF target = new(
        (startPoint.X + endPoint.X) / 2F,
        (startPoint.Y + endPoint.Y) / 2F);
    if (!differenceCanvas.FocusImagePointAtMaximumZoom(target))
    {
        return;
    }

    // ViewChanged 先同步其余画布，再把动态十字与 XYZ 更新到相同原图像素。
    Point pixel = new((int)MathF.Floor(target.X), (int)MathF.Floor(target.Y));
    SetSynchronizedCursor(differenceCanvas, target, pixel);
}
```

**注意**：

1. 极值位置应由测量结果对象保存，不要在按钮点击时重新运行图像算法；胶宽、胶高和胶距可以分别保存对应极值测量线的两个端点。
2. 定位目标优先使用测量线中点，避免把视图中心放在线段端头；胶距可使用胶线边界点和外框点的中点。
3. 只让来源画布修改缩放和平移并触发一次 `ViewChanged`，其余画布复用既有同步机制复制视图，避免五个画布逐个计算并形成递归事件。
4. 视图同步完成后再更新动态十字和 XYZ；来源画布使用活动大号光标，其余画布显示同步光标。
5. 极值位置必须校验有限数值和图像边界；亮度图与深度图存在少量尺寸差异时，读取 Z 前还要分别检查深度帧边界。
6. 没有单一空间位置的统计项，例如整段胶路数量，应显示但禁用定位按钮，不能伪造坐标。
7. WinForms 新增按钮和表格列继续放在 `.Designer.cs`；业务窗体只发布带测量类型、极值类型和原图坐标的定位事件。
8. 无界面自测中若会创建 WinForms 控件，应放在异步 Socket 等测试之后；控件初始化可能安装 UI 同步上下文，若后续异步代码依赖当前上下文且没有消息循环，测试可能等待不退出。

**来源与验证**：

- 来源：工业视觉分段测量公差窗口的极值核对交互。
- 适用版本或环境：.NET 8 WinForms；同样适用于具有自定义缩放画布的 .NET Framework WinForms。
- 验证情况：Debug/Release x64 构建、按钮布局、极值中点、最大缩放、目标居中、单次视图同步和固定发布版无界面自测通过；真实不同 DPI 界面效果待人工复核。
- 最后更新：2026-12-24。
