# VS2022 接入 Python 虚拟环境

## 结论

1. 用官方 python.org 安装器装解释器（winget 的 `Python.Python.3.12 --scope user` 等价），它会写 PEP 514 注册表项，**VS2022 自动识别**，不需要手工填解释器路径。
2. 训练/推理依赖装在项目自己的 `.venv` 里，VS 里通过 **Python 环境 → 添加环境 → 现有环境** 挂载，只对当前项目生效。
3. `.venv` 的基座必须是自己安装的 Python；**不能指向 AI 编程工具或 IDE 自带的运行时**，否则工具升级/卸载后虚拟环境会整体失效。

## 适用场景

- Windows 10/11 + Visual Studio 2022，主工程是 C#，Python 只用来跑训练、导出、批处理脚本。
- 虚拟环境某天突然报“找不到 python312.dll”、标准库缺失，或 `sys.base_prefix` 指向陌生目录。
- 需要在 VS 里直接调试 Python 脚本，而不是每次开命令行。

## 做法

### 1. 安装解释器（用户级，免管理员）

```powershell
winget install --id Python.Python.3.12 --exact --scope user --silent
```

安装器建议勾选：pip、py 启动器、把 Python 加入 PATH（`--scope user` 只会改用户变量）。

### 2. 新开一个终端验证注册与 PATH

```powershell
python -V
py -0p
```

`py -0p` 应列出版本与安装路径；注册表 `HKCU\SOFTWARE\Python\PythonCore\3.12\InstallPath` 存在，
VS2022 才会在“Python 环境”里自动出现“Python 3.12 (64 位)”。已经打开的终端不会刷新 PATH，必须新开。

### 3. 创建虚拟环境（放英文路径）

```powershell
python -m venv D:\venvs\yolo8
D:\venvs\yolo8\Scripts\python.exe -m pip install -U pip
```

路径用英文，是为了避开少数原生库（相机 SDK、TensorRT、部分 OpenCV 构建）对非 ASCII 路径的兼容问题；
源码、数据集、输出目录仍可放在中文路径。

### 4. 在 VS2022 挂载现有虚拟环境

1. 确认 VS 已安装 **Python 开发** 工作负载，否则菜单里没有“Python 环境”窗口。
2. **视图 → 其他窗口 → Python 环境**。
3. **添加环境 → 现有环境**，解释器路径选 `<项目>\.venv\Scripts\python.exe`。
4. 在该环境上右键 **设为默认环境**；工具栏解释器下拉框选中它。

### 5. 大包安装走国内镜像

PyPI 主站在国内下载数十 MB 以上的 wheel（如 opencv-python）经常中途停滞，且不报错只是卡住；
改用镜像索引通常立即恢复：

```powershell
pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
```

CUDA 版 torch 的装法和镜像选择见 [国内网络安装CUDA版PyTorch与YOLO训练环境.md](国内网络安装CUDA版PyTorch与YOLO训练环境.md)。

## 注意事项

- **判断 venv 基座**：查看 `.venv\pyvenv.cfg` 的 `home`。若指向 `...\dsh-runtimes\...`、`...\Code\...`、`...\Cursor\...`
  这类工具目录，就属于“寄生基座”，工具一升级就可能失效；应改用自己安装的 Python 重建。
- 重建成本 = 重新下载依赖；把依赖版本写进 `requirements.txt` 才能快速重装，不要只靠 `pip freeze` 的完整快照。
- 系统 Python 只当入口和基座，**训练依赖不要装到全局 site-packages**，多项目版本会互相覆盖。
- 用户级安装在 `%LOCALAPPDATA%\Programs\Python`，PATH 写在用户变量；`py` 启动器装到 `%LOCALAPPDATA%\Programs\Python\Launcher`。
- VS 的“Python 环境”窗口只影响当前项目/解决方案，不会改动系统默认 `python`。
- 中文输出乱码是控制台代码页问题，`chcp 65001` 或设置 `PYTHONIOENCODING=utf-8`，与训练结果无关。

## 来源与验证

- 来源：项目实践（YOLOv8 训练环境 + VS2022），2026-12-01 实测。
- 适用版本：Python 3.12.x、VS2022 17.14、Windows 11 26200。
- 验证情况：已验证——`python -V`、`py -0p`、HKCU 注册项、venv 内 CUDA 自检与一次识别均正常；
  VS2022 界面内“添加现有环境”与调试启动需要人工点选，未截图验证。
- 最后更新：2026-12-01。
