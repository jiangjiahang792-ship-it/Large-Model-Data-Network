# YOLO 预处理改造提示词（精简版）

> 用途：让 AI 把各项目的 YOLO 推理预处理，统一改成“保持比例缩放 + 白底左上补边”，不涉及背景分析和验证流程。
> 适用：调用 `yolo_openvino.dll` 的项目；需要与旧 `yolo_det.dll` 的结果对齐时。

## 提示词正文

```text
把 YOLO 推理前的图像预处理改成下面这套流程，所有调用 yolo_openvino.dll 的地方统一改：

1. 从模型信息读取输入尺寸 inputWidth × inputHeight，不要写死 640。
2. 计算缩放比例：scale = min(inputWidth / 图像宽, inputHeight / 图像高)。
3. 计算缩放后尺寸：newWidth = round(图像宽 × scale)，newHeight = round(图像高 × scale)，最小为 1。
4. 用 Cv2.Resize 把原图缩放到 (newWidth, newHeight)，插值用 InterpolationFlags.Linear。
5. 新建一张 inputWidth × inputHeight 的白色画布（Scalar(255, 255, 255)），把缩放后的图贴到左上角 (0, 0)。
6. 把这张画布交给 yolo_infer。画布尺寸等于模型输入尺寸，DLL 内部不会再补边。
7. 返回的检测框坐标乘以 1/scale 换算回原图，并裁剪到 [0, 宽] / [0, 高] 范围内。

约束：
- 预处理放在推理封装层（YoloDetector / YoloSession / xxxInference），业务代码不感知。
- 原图尺寸正好等于模型输入尺寸时，跳过缩放和画布，直接推理。
- 这次缩放的耗时计入预处理耗时，不计入推理耗时。
- 不提供界面开关或配置项，固定使用这套流程。
- CPU 和 GPU 两个 DLL 用同一套预处理。

C# 参考实现：

double scale = Math.Min(inputWidth / (double)image.Width, inputHeight / (double)image.Height);
int newWidth = Math.Max(1, (int)Math.Round(image.Width * scale));
int newHeight = Math.Max(1, (int)Math.Round(image.Height * scale));

using var resized = new Mat();
Cv2.Resize(image, resized, new OpenCvSharp.Size(newWidth, newHeight), 0, 0, InterpolationFlags.Linear);

using var canvas = new Mat(inputHeight, inputWidth, MatType.CV_8UC3, new Scalar(255, 255, 255));
using (var roi = new Mat(canvas, new OpenCvSharp.Rect(0, 0, newWidth, newHeight)))
{
    resized.CopyTo(roi);
}

var result = InferCore(canvas, confidenceThreshold, nmsThreshold);

float inverse = (float)(1.0 / scale);
// 每个框：Left/Top/Right/Bottom 都乘以 inverse，再 clamp 到原图边界。
```

## 说明

- 白底（255）和左上角对齐是关键，换成灰底居中会改变边缘目标的分数。
- 深色背景产品使用前，先用几张现场图确认白边没有引入误检。
- 目标数应与旧 `yolo_det.dll` 一致；分数允许有 0.02 以内的差异（OpenVINO 版本不同）。

## 来源与验证

- 来源：项目实践（新旧 DLL 同图同模型对照）。
- 验证情况：已验证——12 张现场图目标数与旧 DLL 一致。
- 最后更新：2026-11-10。
