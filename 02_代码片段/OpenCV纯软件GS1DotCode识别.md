# 片段：OpenCV 纯软件 GS1 DotCode 识别

## 解决什么问题

在不安装 HALCON、不依赖商业许可证的情况下，用 OpenCV 完成 GS1 DotCode 点阵候选、透视拉正和网格采样，再按 DotCode 规范完成码字、遮罩、Reed-Solomon 校验和文本码集解码。

## 适用场景与来源

- OpenCvSharp4.Windows `4.13.0.20260627`；无 HALCON Runtime 和许可证依赖；
- 码字表、点流折叠、遮罩和模 113 Reed-Solomon 逻辑参考 libzint BSD-3-Clause 实现，分发时必须保留第三方许可声明。
- 本文是复现契约和关键片段；113 项码字表必须从已验证的 BSD 源同步，不得由 AI 臆造。

## 复现管线

1. 转连续内存灰度图，通过二值点阵连接、轮廓及 `MinAreaRect` 找到旋转候选；`9×9` 矩形核用于连接点阵。
2. 四角统一排序后透视拉正，线性插值、白色边界；保存原图四角用于结果叠加。
3. 根据候选宽高估计网格行列，尺寸偏移按 `0,-1,+1,-2,+2,-3,+3` 尝试；采样内缩按 `1.0,1.5,2.0,2.5,3.0,0.5` 尝试。
4. 按单元格中心采样点阵，先检查棋盘占用特征，排除普通噪声网格。
5. 枚举 4 次旋转和镜像方向，跳过 DotCode 规范角点，将二维点阵逆折叠为点流。
6. 每 9 bit 映射为 `0..112` 码字；撤销四种遮罩，用模 113 Reed-Solomon 验证校验字。
7. 解码 A/B/C 文本码集、Shift、Upper Shift 和 FNC1；GS1 分隔符统一保留为 `<GS>` 便于界面和日志显示。
8. 多码结果按空间区域去重，不按文本去重；所有候选、网格和方向循环都检查超时和取消。

## 代码片段一：网格采样

```csharp
private static bool[,] SampleGrid(Mat binary, int columns, int rows, double inset)
{
    var grid = new bool[rows, columns];
    double cellWidth = (double)binary.Width / columns;
    double cellHeight = (double)binary.Height / rows;
    for (int row = 0; row < rows; row++)
    {
        for (int column = 0; column < columns; column++)
        {
            int x = Math.Clamp((int)Math.Round((column + 0.5) * cellWidth),
                0, binary.Width - 1);
            int y = Math.Clamp((int)Math.Round((row + 0.5) * cellHeight),
                0, binary.Height - 1);
            grid[row, column] = binary.At<byte>(y, x) < 128;
        }
    }
    return grid;
}
```

## 代码片段二：方向枚举与解码门槛

```csharp
private static IEnumerable<bool[,]> EnumerateOrientations(bool[,] source)
{
    bool[,] current = source;
    for (int rotation = 0; rotation < 4; rotation++)
    {
        yield return current;
        yield return MirrorGrid(current);
        current = RotateGrid(current);
    }
}

private static DecodedDotCode? TryDecode(bool[,] sampled)
{
    if (!HasValidCheckerboardOccupancy(sampled)) return null;
    foreach (bool[,] oriented in EnumerateOrientations(sampled))
    {
        List<bool> bits = UnfoldDotStream(oriented);
        int[]? words = DecodePatternWords(bits); // 必须使用已验证的 113 项表。
        if (words is null) continue;
        foreach (int mask in Enumerable.Range(0, 4))
        {
            int[] unmasked = RemoveMask(words, mask);
            if (ValidateCheckWords(unmasked) && DecodeMessage(unmasked) is { } text)
                return new DecodedDotCode(text, oriented.GetLength(1), oriented.GetLength(0));
        }
    }
    return null;
}
```

## 验收基线

- 三张标准 GS1 DotCode 样图内容必须全部正确，其中含 FNC1 分隔符的结果以 `<GS>` 表示；
- 三张图各旋转 27° 后仍全部命中；
- 将三张样图合成一张多码图，默认 200 ms 内应返回 3 个空间独立结果；
- 已验证的参考耗时：三张单图约 126/38/17 ms，旋转后约 66/41/16 ms，合成多码图约 102 ms；不同 CPU 不应断言绝对耗时相同。

## 注意事项

- DotCode 不是 Data Matrix，不能仅更换 ZXing `Formats`。
- 不得在没有规范或已验证开源实现时自行推测码字表、折叠规则和校验项式。
- 点阵网格尺寸、内缩、方向和遮罩是组合搜索，必须及时检查超时，否则假候选会造成长尾。
- `Mat`、透视矩阵和二值候选必须及时释放，长时间批量运行要监控非托管内存。

## 来源与验证

- 来源：开源条码 Demo 的 OpenCV 专用后端，协议逻辑参考 libzint BSD-3-Clause；
- 验证情况：标准图、27° 旋转、三码合成图和 200 ms 总超时已验证；其他喷印设备与极端模糊未验证；
- 最后更新：2026-11-18。
