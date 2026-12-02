# YOLO 导出 ONNX / OpenVINO 后的原生运行时验证

## 结论

`.pt` 导出成 ONNX / OpenVINO **不算完成**，必须用目标运行时（ONNX Runtime、OpenVINO）按现场的预处理方式再跑一遍，
比对检出数量、类别和框坐标。验证脚本要自己实现 letterbox 与坐标还原，才能证明“现场能加载、算得对”，
也能顺便当作 C# 侧坐标处理的参考实现。

## 适用场景

- 训练完 YOLO 模型，要交给 C# / C++ 程序用 ONNX Runtime 或 OpenVINO 部署；
- 现场结果和训练时对不上，需要判断是“模型问题”还是“预处理/坐标问题”；
- 想确认导出的模型确实能脱离 Python 训练框架独立运行。

不适用：只是在 Python 里用 ultralytics 直接推理（那属于同一套预处理，验证价值低）。

## 做法

1. 导出时按格式传参：ONNX 可以 `simplify`，**OpenVINO 不能传 `simplify`**（会直接断言参数不支持），
   OpenVINO 导出用 `device=cpu`；FP16 用 `quantize=fp16`（旧写法 `half=True` 已废弃）。
2. 用原生接口加载产物：ONNX 用 `onnxruntime.InferenceSession`，OpenVINO 用 `core.compile_model(model, "CPU")`。
3. 预处理必须与训练一致：等比缩放 `r = min(输入宽/原图宽, 输入高/原图高)`，
   **灰度 114 居中补边**，RGB、0~1、NCHW；不要用白底 255 或左上角对齐。
4. 解码输出 `(1, 4+类别数, 框数)`：前 4 行是 `cx、cy、w、h`，其余是各类别分数（YOLOv8 起无 objectness）。
   先按置信度筛，再做 NMS。
5. 坐标还原 `x = (x - pad_x) / r`、`y = (y - pad_y) / r`，最后裁剪到原图范围。
6. 两条产物互相对比：同一个输入，ONNX 与 OpenVINO 的检出应完全一致；再与 `.pt` 结果比一次。

## 示例

```python
# 输出解码要点（形状 1×84×N，80 类检测）
pred = output[0].T                      # (N, 84)
boxes, scores = pred[:, :4], pred[:, 4:]
class_ids = scores.argmax(axis=1)
conf = scores[np.arange(len(scores)), class_ids]
keep = conf > 0.25
top_left = boxes[:, :2] - boxes[:, 2:4] / 2   # NMS 需要左上角 + 宽高
```

坐标还原与补边：

```python
x1 = (cx - w / 2 - pad_x) / ratio
y1 = (cy - h / 2 - pad_y) / ratio
```

## 注意事项

- OpenVINO 产物是**目录**（`.xml` + `.bin` + `metadata.yaml`），部署时缺一个就加载失败；类别名在 `metadata.yaml` 里。
- ONNX 的类别名写在模型元数据 `names` 字段里，可以直接读出来，不必再维护一份类别表。
- Windows 上 `cv2.imread` 读不了中文路径，会静默返回 `None`；用 `np.fromfile + cv2.imdecode`，
  写文件用 `cv2.imencode(...).tofile(...)`。
- 原生验证默认走 CPU；要测 GPU 需要额外装 `onnxruntime-gpu` 或 OpenVINO GPU 插件，注意和驱动版本匹配。
- 现场若坚持用白底左上补边，训练集也必须按同样方式补边生成，否则训练/推理分布不一致会掉点。

## 来源与验证

- 来源：项目实践（yolov8n 训练后导出 ONNX / OpenVINO 并用原生运行时验证）。
- 适用版本：ultralytics 8.4.x、onnx 1.23、onnxslim 0.1.99、onnxruntime 1.32、openvino 2026.5，Windows 11。
- 验证情况：已验证——同一张图在 `.pt`、`.onnx`、OpenVINO IR 三条路径上检出结果一致（person×4、bus×1），
  CPU 单张约 24 ms；GPU 执行提供器与 TensorRT 未验证。
- 最后更新：2026-12-02。
