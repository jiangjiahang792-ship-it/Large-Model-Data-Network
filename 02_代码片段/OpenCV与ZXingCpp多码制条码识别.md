# 片段：OpenCV 与 ZXingCpp 多码制条码识别

## 解决什么问题

在 WinForms/.NET 客户端中用同一套服务识别常用一维码和二维码，同时处理 ROI、低对比、轻微模糊、反色、旋转、小码、多码及原图坐标还原。

## 适用场景

- .NET 8 Windows x64、OpenCvSharp4.Windows `4.13.0.20260627`、ZXingCpp `0.5.3`、ZXing.Net `0.16.11`；
- QR Code、Data Matrix、Aztec、PDF417、MaxiCode、Code 128/GS1-128、Code 39、Code 93、EAN/UPC、ITF/ITF-14、Codabar、GS1 DataBar；
- 不包含特殊 DPM 和 GS1 DotCode 的完整实现，这两项分别见同目录专项文档。

## 架构与处理顺序

1. `IBarcodeRecognitionService` 只接收 `Mat`、可选 `Rect`、码制和总超时；界面不直接调用解码库。
2. ROI 先裁到图像边界；原图克隆作为最终叠加底图，禁止用 ROI 图替换主预览。
3. QR 的自动/专用模式先用 OpenCV `QRCodeDetector` 多码和单码入口，再用 ZXingCpp 补充。
4. ZXingCpp 按选定码制限制 `Formats`；全局自动用 `AllReadable`，一维码自动用 `AllLinear`。
5. 候选顺序固定为：原图→灰度增强→Otsu→自适应二值→小码放大；非原图候选首次命中后停止，减少无效扫描。
6. 每个原生解码结果必须 `Dispose`；服务销毁时释放 `QRCodeDetector` 和可复用后端。

## 代码片段一：ZXingCpp 读取器与码制映射

```csharp
private static BarcodeReader CreateReader(BarcodeCodeType type) => new()
{
    Formats = type switch
    {
        BarcodeCodeType.QrCode => BarcodeFormat.QRCode,
        BarcodeCodeType.DataMatrix => BarcodeFormat.DataMatrix,
        BarcodeCodeType.Aztec => BarcodeFormat.Aztec,
        BarcodeCodeType.Pdf417 => BarcodeFormat.PDF417,
        BarcodeCodeType.MaxiCode => BarcodeFormat.MaxiCode,
        BarcodeCodeType.LinearAutomatic => BarcodeFormat.AllLinear,
        BarcodeCodeType.Code128 => BarcodeFormat.Code128,
        BarcodeCodeType.Code39 => BarcodeFormat.Code39,
        BarcodeCodeType.Code93 => BarcodeFormat.Code93,
        BarcodeCodeType.EanUpc => BarcodeFormat.EANUPC,
        BarcodeCodeType.Itf => BarcodeFormats.Parse("ITF,ITF14"),
        BarcodeCodeType.Codabar => BarcodeFormat.Codabar,
        BarcodeCodeType.Gs1DataBar => BarcodeFormat.DataBar,
        _ => BarcodeFormat.AllReadable,
    },
    TryRotate = true,
    TryInvert = true,
    TryDownscale = true,
    TryHarder = true,
    MaxNumberOfSymbols = 64,
    ReturnErrors = false,
};
```

## 代码片段二：通用预处理候选

```csharp
yield return new Candidate("原图", image.Clone(), 1.0, 0, 0);
using var gray = new Mat();
Cv2.CvtColor(image, gray, ColorConversionCodes.BGR2GRAY);
using var denoised = new Mat();
Cv2.GaussianBlur(gray, denoised, new Size(3, 3), 0);
using var clahe = Cv2.CreateCLAHE(2.0, new Size(8, 8));
using var enhanced = new Mat();
clahe.Apply(denoised, enhanced);
yield return new Candidate("灰度增强", enhanced.Clone(), 1.0, 0, 0);

var otsu = new Mat();
Cv2.Threshold(enhanced, otsu, 0, 255, ThresholdTypes.Binary | ThresholdTypes.Otsu);
yield return new Candidate("Otsu二值", otsu, 1.0, 0, 0);

var adaptive = new Mat();
Cv2.AdaptiveThreshold(enhanced, adaptive, 255,
    AdaptiveThresholdTypes.GaussianC, ThresholdTypes.Binary, 31, 5);
yield return new Candidate("自适应二值", adaptive, 1.0, 0, 0);

if (Math.Max(image.Width, image.Height) < 1800)
{
    double scale = Math.Clamp(1800.0 / Math.Max(image.Width, image.Height), 1.5, 3.0);
    var enlarged = new Mat();
    Cv2.Resize(enhanced, enlarged, new Size(), scale, scale, InterpolationFlags.Cubic);
    yield return new Candidate("小码放大", enlarged, scale, 0, 0);
}
```

## 代码片段三：解码与原图坐标还原

```csharp
using var gray = candidate.Image.CvtColor(ColorConversionCodes.BGR2GRAY);
var view = new ImageView(gray.Data, gray.Width, gray.Height, ImageFormat.Lum);
foreach (var decoded in reader.From(view))
{
    using (decoded)
    {
        Point2f ToOriginal(int x, int y) => new(
            (float)((x - candidate.OffsetX) / candidate.Scale + roi.X),
            (float)((y - candidate.OffsetY) / candidate.Scale + roi.Y));
        var p = decoded.Position;
        Point2f[] corners =
        {
            ToOriginal(p.TopLeft.X, p.TopLeft.Y),
            ToOriginal(p.TopRight.X, p.TopRight.Y),
            ToOriginal(p.BottomRight.X, p.BottomRight.Y),
            ToOriginal(p.BottomLeft.X, p.BottomLeft.Y),
        };
        // 用“码制:内容”去重，再将四角和外接矩形写入统一结果。
    }
}
```

## 验收基线

- Release 构建必须 0 警告、0 错误；
- 至少生成 Code 128、EAN-13、Code 39 样本，分别通过专用模式、一维码自动和全局自动解码；
- 验证旋转、反色、多码、紧 ROI 和放大候选的四角仍落在原图对应码区；
- 默认总超时可设 200 ms，但 DPM 等复杂场景需由用户根据图像大小调整。

## 注意事项

- 不要只开 `QRCodeDetector`后就宣称支持一维码；一维码由 ZXingCpp 执行。
- ROI 扩展、补边和放大后必须同时保存偏移和缩放比，否则叠加框会错位。
- `AllReadable` 更全面但通常慢于指定码制；现场已知码制时应限定格式。
- Windows 发布必须带上 ZXingCpp 的对应 RID 原生库，不能只拷贝托管 DLL。

## 来源与验证

- 来源：开源 WinForms 多码制条码识别 Demo 的已验证实现；
- 验证：Code 128、EAN-13、Code 39 三种样本的专用、一维自动、全局自动模式已验证；其余一维码已接口和编译验证，现场图部分验证；
- 最后更新：2026-11-18。
