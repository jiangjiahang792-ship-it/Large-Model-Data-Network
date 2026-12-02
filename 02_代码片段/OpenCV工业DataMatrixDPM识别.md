# 片段：OpenCV 工业 Data Matrix DPM 识别

## 解决什么问题

识别金属或塑料表面的低对比、反光、旋转、紧贴工件边缘、多工件 Data Matrix DPM，避免通用 ZXing 直接扫描漏识或耗时过长。

## 适用场景与依赖

- OpenCvSharp4.Windows `4.13.0.20260627`、ZXingCpp `0.5.3`、ZXing.Net `0.16.11`；
- ECC200/DMRE 矩形码，已验证主尺寸 `12×26`，兼容 `16×36`、`8×18`、`12×36`、`16×48`、`8×32`、`24×48`、`24×36`、`26×40`、`26×48`；
- 参数来自特定工业样图，换镜头、曝光或码尺寸后必须重新回归。

## 复现管线

1. 用户紧 ROI 按短边 `25%` 外扩，补边限制 `40..120 px`；解码后只保留码中心仍在用户 ROI 内的结果。
2. 转灰度；使用固定阈值 `75/105/135/165` 和自适应块 `31/61, C=7`反色二值化；`3×3` 矩形核闭运算一次。
3. 轮廓转 `MinAreaRect`，候选限制：宽≥50、高≥22、宽高比 `1.3..4.8`、面积比≥0.00008；IoU `>0.82` 局部去重。
4. 图像短边≥1200时，全图检测后再做 `600..900 px` 重叠分块，步长为 `max(360, 3/4分块)`；全局 IoU `>0.72` 去重，按评分取前 192。
5. 通过亮金属外圈估计工件：长边缩到 1200、9×9 高斯、Otsu、11×11 椭圆核闭运算两次；半径≥短边 7%、填充比≥0.45。
6. 每个工件使用独立 ZXingCpp Reader 并行解码；主尺寸 `12×26` 优先，失败才尝试其他尺寸；单工件预算上限 2500 ms。
7. 候选透视拉正后先尝试 ZXingCpp 灰度/二值图，再按标准行列重建模块网格，修正 Data Matrix 定位边，最后送 ZXing.Net `BitMatrix` 纠错核心。

## 代码片段：模块网格重建

```csharp
private static string? DecodeGrid(Mat rectified, int rows, int columns,
    CancellationToken cancellationToken)
{
    using var binary = new Mat();
    Cv2.Threshold(rectified, binary, 0, 255,
        ThresholdTypes.Binary | ThresholdTypes.Otsu);
    using var averages = new Mat();
    Cv2.Resize(binary, averages, new Size(columns, rows), 0, 0,
        InterpolationFlags.Area);

    foreach (int threshold in new[] { 96, 128, 160 })
    {
        cancellationToken.ThrowIfCancellationRequested();
        using var grid = new Mat();
        Cv2.Threshold(averages, grid, threshold, 255, ThresholdTypes.Binary);
        string? content = DecodeCorrectedBitMatrix(grid); // 省略：定位边定向与 ZXing.Net Decoder。
        if (!string.IsNullOrWhiteSpace(content)) return content;
    }
    return null;
}
```

## 强反光补偿契约

- 模块中心采样偏移：`(-2,-6)`、`(0,0)`、`(-3,-3)`、`(-4,-2)`、`(2,-2)`、`(-2,2)`；
- 每个采样网格尝试阈值 `70/90/110`、`Otsu±30`、`Otsu±15`、`Otsu`，全部限制到 `20..235`；
- 定位边必须先判定两条相邻实线边，再旋转/镜像到标准方向；只修复协议固定外边，禁止改写内部数据模块。

## 性能与验收基线

- 先全部候选快速主尺寸，再进入多尺寸兜底；禁止对第一个假候选先做全尺寸穷举。
- 所有阈值、分块、轮廓、透视、采样和纠错循环都必须响应同一 `CancellationToken`。
- 已验证 30 张工业图共 90 个 DPM，累计约 87.2 s，平均约 2.9 s/张；九码图约 1.8 s 完整识别 9 个。
- 默认 200 ms 总超时下，全图可协作停止；已验证紧邻码区的 `650×400` ROI 约 86 ms 成功解码。

## 注意事项

- 金属紧框 ROI 直接硬裁会丢定位上下文；必须分离“用户 ROI”和“实际识别 ROI”。
- 多码不能仅按文本去重，相同内容位于不同工件时必须保留；应按空间 IoU/中心距去重。
- 该参数组是已验证基线，不是所有 DPM 现场的通用常量。
- ZXingCpp 托管与原生库在 Windows 上可能仅大小写不同，必须按 RID 精确解析原生 `ZXing.dll`，另见“Windows托管与原生DLL同名冲突”。

## 来源与验证

- 来源：开源条码 Demo 中的 OpenCV 旋转候选、网格恢复和 ZXing 纠错实现；
- 验证情况：多码、任意角度、紧 ROI、强反光、超时和 30 张回归已验证；换硬件后未验证；
- 最后更新：2026-11-18。
