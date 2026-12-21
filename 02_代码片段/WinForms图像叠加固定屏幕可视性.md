# 片段：WinForms 图像缩放时保持 ROI 与状态牌清晰

## 解决什么问题

工业视觉画布通常先把原图坐标转换为控件坐标。若 ROI 画笔宽度继续直接乘图像缩放比例，整图适应窗口时线条会压成零散像素；若把 OK/NG 标签放在图像坐标中，平移或缩放后也会离开固定位置。

## 适用场景

- .NET WinForms 图像检测、测量、标注或深度图画布；
- 画布支持鼠标滚轮缩放和平移；
- 生产界面需要始终看清红绿 ROI 和固定位置的检测状态；
- 不适用于需要按真实物理宽度显示线条的标定视图。

## 代码片段

```csharp
// 片段：先转屏幕坐标，再限制线宽；状态牌不参与图像坐标变换。
private float GetOverlayWidth(float imageScale)
{
    float dpi = Math.Max(1F, DeviceDpi / 96F);
    return Math.Clamp(14F * imageScale, 4F * dpi, 9F * dpi);
}

private static PointF ImageToClient(PointF point, float scale, PointF origin) =>
    new(origin.X + point.X * scale, origin.Y + point.Y * scale);

private void DrawStatusPath(
    Graphics graphics,
    PointF imageStart,
    PointF imageEnd,
    bool isOk,
    float scale,
    PointF origin)
{
    float dpi = Math.Max(1F, DeviceDpi / 96F);
    float width = GetOverlayWidth(scale);
    PointF start = ImageToClient(imageStart, scale, origin);
    PointF end = ImageToClient(imageEnd, scale, origin);
    using Pen outline = new(Color.FromArgb(220, Color.Black), width + 2F * dpi);
    using Pen status = new(isOk ? Color.LimeGreen : Color.Red, width);
    foreach (Pen pen in new[] { outline, status })
    {
        pen.StartCap = LineCap.Round;
        pen.EndCap = LineCap.Round;
        pen.LineJoin = LineJoin.Round;
        graphics.DrawLine(pen, start, end);
    }
}

private void DrawStatusBadge(Graphics graphics, string text, Color color)
{
    float dpi = Math.Max(1F, DeviceDpi / 96F);
    RectangleF badge = new(
        ClientSize.Width - 110F * dpi,
        ClientSize.Height - 66F * dpi,
        96F * dpi,
        52F * dpi);
    using Brush background = new SolidBrush(color);
    using Font font = new("Microsoft YaHei UI", 20F, FontStyle.Bold);
    graphics.FillRectangle(background, badge);
    TextRenderer.DrawText(
        graphics,
        text,
        font,
        Rectangle.Round(badge),
        Color.White,
        TextFormatFlags.HorizontalCenter | TextFormatFlags.VerticalCenter);
}
```

## 使用说明

1. 原图、ROI、测量结果仍保存原图像素坐标，绘制前统一转换为控件坐标。
2. ROI 线宽可随 `imageScale` 适度变化，但必须限制最小和最大屏幕宽度；DPI 只影响屏幕宽度，不应再次乘原图尺寸。
3. 常态胶路线与卡尺宽度范围、极值测量线分开控制；生产界面可只启用端点到端点的状态路线。
4. OK/NG/等待检测状态牌应在全部图像叠加绘制完成后最后绘制，并直接使用 `ClientSize` 定位。

## 注意事项

- 不要在 `Graphics.ScaleTransform` 仍生效时用固定 `Pen.Width`，否则画笔仍会跟着世界坐标缩放；优先显式转换点坐标。
- 高对比叠加可使用“轻量黑色描边 + 红绿实线”；不要为了缩小时可见而叠加过宽的白色高亮带，否则会遮挡真实胶边和深度纹理。线宽应以目标窗口 DPI 下的实际观感验证，4～9 个逻辑屏幕像素可作为生产主界面的起始范围，并非固定标准。
- 识别中心线可能只覆盖局部强响应。生产界面需要显示完整检测分段时，应单独绘制分段端点到端点路线，不能用卡尺矩形范围冒充胶路。
- 频繁重绘时不要为每个采样点创建画笔；每次 `OnPaint` 按颜色复用少量 `Pen`，结束后统一释放。

## 来源与验证

- 来源：三段深度图点胶检测主界面的胶路 ROI 与 OK/NG 状态显示。
- 适用版本或环境：.NET 8 WinForms；同样适用于支持高 DPI 的 .NET 6 及以上 WinForms。
- 验证情况：Debug/Release x64 构建和无界面回归通过；三段真实 TIFF 经 Socket 检测后，4～9 个逻辑屏幕像素的胶路线兼顾适应窗口可见性和胶边细节，去除粗白色高亮带后状态牌仍固定在画布右下角。
- 最后更新：2026-12-21。
