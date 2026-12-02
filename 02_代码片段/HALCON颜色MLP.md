# 片段：HALCON 多类别颜色 MLP 的训练与单搜索框识别

## 解决什么问题

统一 C#、OpenCV、WinForms 与 HALCON 之间的 ROI 坐标、角度、训练类别和识别后处理，避免“能训练但现场分类不一致”、旋转框镜像、背景混入以及模型被提前释放。

## 适用场景

- .NET Framework / C# WinForms，HALCON .NET；
- RGB 三通道图像，多种目标颜色加一个背景类别；
- 从同一幅原始彩色图按取色 ROI 训练，在一个正式搜索框中一次分类；
- 阈值与形态学参数必须以目标项目实测为准，示例中的 `245`、`0.5` 来自已验证项目，不是所有现场的通用常量。

## 代码片段一：坐标转换与训练类别区域

```csharp
// 放在 HALCON 颜色服务中。OpenCV/界面正角在屏幕上顺时针，HALCON Phi 为数学正方向弧度。
private static double ToHalconPhi(float openCvDegrees)
{
    double phi = -openCvDegrees * Math.PI / 180.0;
    while (phi <= -Math.PI / 2.0) phi += Math.PI;
    while (phi > Math.PI / 2.0) phi -= Math.PI;
    return phi;
}

private static void AppendClassRegion(
    HObject grayImage, RotatedRect roi, double maximumGray, ref HObject classes)
{
    // HALCON：Row=Y、Column=X、Length1=宽半长、Length2=高半长。
    HOperatorSet.GenRectangle2(out HObject region,
        roi.Center.Y, roi.Center.X, ToHalconPhi(roi.Angle),
        roi.Size.Width / 2.0, roi.Size.Height / 2.0);
    using (region)
    {
        HOperatorSet.ReduceDomain(grayImage, region, out HObject reduced);
        using (reduced)
        {
            HOperatorSet.Threshold(reduced, out HObject threshold, 0, maximumGray);
            using (threshold)
            {
                HOperatorSet.ConcatObj(classes, threshold, out HObject combined);
                classes.Dispose();
                classes = combined;
            }
        }
    }
}

// rgb 必须是取色时的同一幅原始三通道图；不要用抽样像素重建合成色条图。
HOperatorSet.Rgb1ToGray(rgb, out HObject gray);
using (gray)
{
    HOperatorSet.GenEmptyObj(out classes);
    foreach (RotatedRect targetRoi in targetRois)
        AppendClassRegion(gray, targetRoi, 245, ref classes);
    AppendClassRegion(gray, backgroundRoi, 255, ref classes);
}

int classCount = targetRois.Count + 1;
HOperatorSet.CreateClassMlp(3, 2 * classCount, classCount,
    "softmax", "normalization", classCount - 1, 42, out HTuple mlpHandle);
HOperatorSet.AddSamplesImageClassMlp(rgb, classes, mlpHandle);
HOperatorSet.TrainClassMlp(mlpHandle, 500, 0.001, 0.001,
    out HTuple trainingError, out HTuple errorLog);
```

## 代码片段二：单搜索框分类和最大区域提取

```csharp
// searchRect 为已裁到图像边界的 OpenCV Rect；HALCON rectangle1 参数仍是 Y/X 顺序。
HOperatorSet.GenRectangle1(out HObject searchDomain,
    searchRect.Y, searchRect.X, searchRect.Bottom - 1, searchRect.Right - 1);
using (searchDomain)
{
    HOperatorSet.ReduceDomain(rgb, searchDomain, out HObject reduced);
    using (reduced)
    {
        HOperatorSet.ClassifyImageClassMlp(
            reduced, out HObject classRegions, mlpHandle, 0.5);
        using (classRegions)
        {
            for (int classIndex = 0; classIndex < targetProfiles.Count; classIndex++)
            {
                if (!targetProfiles[classIndex].IsDetectionEnabled) continue;

                HOperatorSet.SelectObj(classRegions, out HObject selected, classIndex + 1);
                using (selected)
                {
                    HOperatorSet.DilationCircle(selected, out HObject dilated, 1.5);
                    using (dilated)
                    {
                        HOperatorSet.FillUpShape(
                            dilated, out HObject filled, "area", 1, 200000);
                        using (filled)
                        {
                            HOperatorSet.Connection(filled, out HObject connected);
                            using (connected)
                            {
                                // AreaCenter 后选择最大面积对象；Column 对应中心 X，Row 对应中心 Y。
                                HOperatorSet.AreaCenter(connected,
                                    out HTuple areas, out HTuple rows, out HTuple columns);
                                // 省略：按 areas 最大值选择对象、面积判定和结果对象转换。
                            }
                        }
                    }
                }
            }
        }
    }
}
```

## 使用说明

1. 每个目标颜色保存自己的训练 ROI；背景另存一个 ROI；样本或 ROI 改变后旧模型立即失效并要求重训。
2. 类别顺序必须稳定：目标颜色按配置列表顺序，背景永远放最后；模型同时保存类别与样本标识映射。
3. 训练类别与业务判定类别必须分开：用于拉开分类边界的颜色仍参与模型训练，但可在运行输出、显示、存在性和线序判定中统一忽略。例如训练左、中、右三色时，业务可以只要求中、右存在且 `中.Column < 右.Column`，不得因左色缺失而判 NG，也不得绘制左色结果。
4. 正式识别只调用一次 `ClassifyImageClassMlp`，再按类别索引取区域；不要每种颜色重复转换和分类整幅图。
5. 原生模型句柄由独立服务管理；窗口仅关闭但仍被主流程复用时，不要在 `FormClosed` 释放服务，应在对象真正 `Dispose` 时释放。

## 注意事项

- `GenRectangle2(Row, Column, Phi, Length1, Length2)` 不是 X/Y/角度制；角度还要处理正负方向。
- 旋转搜索框若转成 `BoundingRect + GenRectangle1`，实际识别的是水平外接矩形；要求严格旋转域时必须使用 `GenRectangle2`。
- 分类后形态学可能把区域扩到搜索域外，应再次 `ClipRegion` 到搜索范围。
- `HObject`、`HTuple`、序列化项和 MLP 句柄必须成对释放；并发推理与切换模型需要明确生命周期策略。
- 客户端必须携带匹配位数和版本的 HALCON 托管库、原生库及许可证；x64 原生库要求进程固定为 x64。
- 自动测试至少覆盖：模型序列化恢复、旋转角正负转换、搜索域外干扰、停用类别、缺色、顺序错误和窗口关闭后继续检测。

## 来源与验证

- 来源：现场参考程序迁移、用户纠正及当前项目实现；
- 适用版本或环境：HALCON .NET，多类别 RGB MLP，Windows x64；
- 验证情况：四目标加背景训练、单框识别、模型恢复、类别停用、角度转换及 Debug/Release 构建已验证；训练三色但仅判定中右线序已通过项目构建和源码链路检查，现场图像效果未验证；严格旋转搜索域和现场光照变化部分验证；
- 最后更新：2026-11-20。
