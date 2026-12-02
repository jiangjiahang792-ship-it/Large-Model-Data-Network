# 国内网络安装 CUDA 版 PyTorch 与 YOLO 训练环境

## 结论

Windows 上要跑 GPU 训练，**不能直接 `pip install torch`**（PyPI 上的 Windows wheel 是 CPU 版）；
装 CUDA 版必须用带 `cuXXX` 的索引。官方 `download.pytorch.org` 在国内单连接常低于 0.2 MB/s，
2.8 GB 的 wheel 基本装不下来，改用**国内 PyTorch 镜像索引**；仍失败时用**分段并发下载 + sha256 校验**再装本地文件。
装完必须用一次真实矩阵乘法验证显卡能算，而不是只看 `torch.cuda.is_available()`。

## 适用场景

- Windows 10/11 + NVIDIA 显卡，搭建 YOLO（ultralytics）训练/识别环境；
- 公司网络无法稳定访问 `download.pytorch.org` 或 `github.com` 大文件；
- 多次遇到 pip 报 `THESE PACKAGES DO NOT MATCH THE HASHES FROM THE REQUIREMENTS FILE`。

不适用：Linux 服务器（可直接用官方 index）、无 NVIDIA 显卡的纯 CPU 推理场景。

## 背景

- PyPI 上 Windows 的 `torch` wheel 是 CPU 版；CUDA 版只发布在 `download.pytorch.org/whl/cuXXX`。
- 国内直连该站点实测约 0.1 MB/s，2.8 GB 需要数小时，中途极易断流。
- 断流后 pip 报的往往不是“下载失败”，而是 **hash 不一致**：它把被截断的文件当成了完整文件去校验，容易误导排查方向。
- 单连接从国内镜像下载同一个 wheel 也会中途掉速（实测从 7 MB/s 掉到 0.7 MB/s 后中断）。

## 做法

1. **确定 CUDA 版本**：`nvidia-smi` 右上角的 `CUDA Version` 是驱动支持的上限，wheel 的 `cuXXX` 只要不超过它即可（向后兼容）。
   例如驱动支持 13.1，可以装 `cu128`。
2. **确定 Python 版本对应标签**：Python 3.12 → `cp312`，64 位 → `win_amd64`。
3. **优先用镜像索引安装**（SJTU 的 `cu128` 目录是标准 PEP 503 simple 索引，可直接当 `--index-url`）：

   ```powershell
   python -m pip install torch==2.9.1 torchvision==0.24.1 `
       --index-url https://mirror.sjtu.edu.cn/pytorch-wheels/cu128/ `
       --extra-index-url <国内 PyPI 镜像> `
       --no-cache-dir
   ```

4. **仍然 hash 不一致时**：先用分段并发下载把 wheel 落到本地，校验 `sha256` 与官方索引一致，再 `pip install <本地 whl>`。
   要点：12 个 `Range` 请求并发、每段断点重试、完成后整体校验，避免整体重下。
5. **装完立即自检**：

   ```python
   import torch
   print(torch.__version__, torch.version.cuda, torch.cuda.is_available())
   a = torch.rand(1024, 1024, device="cuda"); b = torch.rand(1024, 1024, device="cuda")
   (a @ b).mean().item()
   ```

## 示例

镜像下载吞吐对比（同一文件、同一时段，实测）：

| 来源 | 单连接 | 多连接 |
| --- | --- | --- |
| `download.pytorch.org` | 0.1 MB/s | 不适合 |
| 国内 PyPI 镜像的 pytorch-wheels | 0.17 MB/s（首段） | 未测 |
| SJTU pytorch-wheels | 7 MB/s 起步后掉速 | 4 连接 5.5 MB/s，12 连接可跑满 |

## 注意事项

- `+cu128` 是本地版本号，`torch==2.9.1` 能匹配到 `2.9.1+cu128`，不会冲突。
- 有些镜像对无 `User-Agent` 的请求返回 **403**（不是 404），用浏览器 UA 探测即可确认文件其实存在。
- `--no-cache-dir` 很重要：缓存里的旧 wheel 会掩盖问题，还会多占一份磁盘。
- 下载下来的 2~3 GB wheel 装完立刻删除，不要留在项目目录里。
- 训练与推理默认使用 **letterbox（灰度 114 居中补边）**；若现场 C# 侧使用“白底 255 + 左上对齐补边”，
  训练与部署预处理不一致会掉点，坐标回算公式也不同，详见 `06_提示词/YOLO预处理对齐旧版提示词.md`。
- 中文路径可以正常训练（ultralytics 内部用 `np.fromfile + cv2.imdecode` 读图），但命令行里必须加引号。

## 来源与验证

- 来源：项目实践（YOLO 训练环境搭建），镜像与下载行为为 2026-12-01 实测。
- 适用版本：Python 3.12、torch 2.9.1+cu128、torchvision 0.24.1+cu128、ultralytics 8.4.x，Windows 11 + RTX 4060 Laptop 8 GB。
- 验证情况：已验证——wheel sha256 与官方一致，`torch.cuda.is_available()` 为 True，GPU 矩阵乘法与一次完整训练/识别均跑通。
- 最后更新：2026-12-01。
