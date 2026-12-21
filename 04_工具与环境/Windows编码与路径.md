# Windows 编码与路径

> 处理中文、乱码、路径异常时的速查。C# 规范见 [CSharp开发规范](../01_代码规范/CSharp开发规范.md) 第 11 节。

## 1. 文件编码

- 源码、配置、Markdown 统一使用 UTF-8；同一项目内保持一致，优先无 BOM。
- 不要用系统默认编码（简体中文 Windows 通常是 GBK/936）保存新文件。
- 读取历史文件时先确认编码，不要默认按 UTF-8 强行解码，否则中文会变乱码。
- JSON、XML、CSV 对外交换时明确写 UTF-8，避免对方按本地代码页解析。

## 2. 控制台与 PowerShell

控制台默认代码页可能不是 UTF-8，中文输出会乱码。临时切换：

```powershell
chcp 65001
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8
```

Windows PowerShell 5.1 读取脚本源码时不会把“无 BOM 的 UTF-8”稳定识别为 UTF-8；脚本内只要包含中文字符串、中文路径或中文异常消息，就可能按系统 ANSI 代码页解析并直接产生语法错误。需要兼容 Windows PowerShell 5.1 的 `.ps1` 文件应保存为 **UTF-8 BOM**，并实际使用 `powershell.exe -NoProfile -File ...` 回归；仅在 PowerShell 7 中运行通过不能代表客户机兼容。纯 C#、JSON 和 Markdown 文件仍按项目既有编码约定处理，不要把这一例外无差别扩散到全部文件。

在脚本里读写文件时显式指定编码，不依赖默认值：

```powershell
$text = [System.IO.File]::ReadAllText($path, [System.Text.Encoding]::UTF8)
$utf8NoBom = New-Object System.Text.UTF8Encoding($false)
[System.IO.File]::WriteAllText($path, $text, $utf8NoBom)
```

## 3. 读取 GBK 等旧编码

.NET Core 默认不注册代码页编码，读取 GBK 前需要注册：

```csharp
// 读取旧系统导出的 GBK 文件时使用；新文件一律 UTF-8。
Encoding.RegisterProvider(CodePagesEncodingProvider.Instance);
var text = File.ReadAllText(path, Encoding.GetEncoding(936));
```

注意：`Encoding.Default` 在不同运行时和系统上含义不同，不要用它做持久化格式。

## 4. Windows 路径规则

- 使用 `Path.Combine` 拼接，不手写 `\` 或 `/`。
- 使用 `Path.GetFullPath` 规范化，处理 `..` 和混合分隔符。
- 路径比较：Windows 不区分大小写，用 `OrdinalIgnoreCase`；跨平台代码用 `Ordinal`。
- 目录名和文件名不能以空格或点结尾；Windows 会静默去掉，导致“文件明明创建了却找不到”。
- 保留名不能作为文件名：`CON`、`PRN`、`AUX`、`NUL`、`COM1` 到 `COM9`、`LPT1` 到 `LPT9`。
- 单个路径段建议不超过 255 个字符。
- 网络路径使用 UNC 形式，并考虑断网、权限、延迟。

## 5. 长路径（超过 260 字符）

- Windows 10 1607 以后可通过组策略或注册表启用长路径支持。
- .NET Core 应用在系统启用后通常可以处理长路径；.NET Framework 需要额外配置。
- 不要依赖 `\\?\` 前缀作为常规方案，它会影响路径规范化和部分 API。
- 安装目录层级尽量短，避免“公司名/产品名/版本/模块/资源/…”层层嵌套。

## 6. 中文路径

- 必须实际测试：安装目录含中文、含空格、含括号。
- 部分原生库按系统代码页解析路径，遇到中文可能加载失败；解决方式见 [中文路径加载失败](../05_问题与解决/中文路径加载失败.md)。
- 日志中记录完整路径，方便判断是路径问题还是文件缺失。
- 临时目录、缓存目录也可能含中文用户名，不能假设一定是 ASCII。

## 7. 换行符

- 同一仓库统一换行符；Windows 常用 CRLF，跨平台仓库常用 LF。
- Git 仓库建议设置 `.gitattributes` 或 `core.autocrlf`，避免整文件因换行符变化产生无意义 diff。
- 生成给第三方解析的文本文件时，明确约定换行符。

## 8. 排查顺序

1. 确认文件真实存在，路径大小写、空格、扩展名正确。
2. 确认进程位数与原生库位数一致。
3. 输出 `Path.GetFullPath` 后的完整路径和文件是否存在。
4. 用纯 ASCII 路径对照测试，判断是否编码问题。
5. 检查当前用户对目录的读写权限。
6. 检查杀毒软件、组策略、网络盘是否拦截。
