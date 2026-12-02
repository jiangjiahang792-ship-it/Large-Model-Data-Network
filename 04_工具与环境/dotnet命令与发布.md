# dotnet 命令与发布

> 命令中的路径一律使用相对路径或项目文件名，不写本机绝对路径。

## 1. 常用命令

| 目的 | 命令 | 说明 |
| --- | --- | --- |
| 查看 SDK 与运行时 | `dotnet --info` | 先确认版本，再排查“本机能跑、别人不能跑” |
| 还原依赖 | `dotnet restore` | CI 上建议显式执行，便于定位源问题 |
| 构建 | `dotnet build -c Release` | 发布前必须用 Release 验证 |
| 运行测试 | `dotnet test -c Release` | 单元测试与集成测试分开跑 |
| 格式检查 | `dotnet format --verify-no-changes` | CI 中作为门禁，避免格式漂移 |
| 发布 | `dotnet publish` | 见下文 |
| 清理 NuGet 缓存 | `dotnet nuget locals all --clear` | 排查包损坏、版本错乱时使用 |
| 列出运行时 | `dotnet --list-runtimes` | 确认目标机器是否安装了对应运行时 |
| 列出 SDK | `dotnet --list-sdks` | 确认构建机版本 |

## 2. 自包含单文件发布

```powershell
dotnet publish .\src\App\App.csproj -c Release -r win-x64 --self-contained true `
  -p:PublishSingleFile=true `
  -p:IncludeNativeLibrariesForSelfExtract=true `
  -o .\artifacts\publish
```

适用场景：客户端不允许安装 .NET 运行时，或需要绿色部署。

注意：

1. 单文件只是打包方式，原生库仍要能被解压和加载；发布后必须在干净机器上实测。
2. `PublishTrimmed=true` 会裁剪反射用到的类型，使用反射、序列化、依赖注入扫描时要谨慎，先跑完整回归。
3. 需要更快启动时可加 `-p:PublishReadyToRun=true`，但会增大体积。
4. 目标架构写明确（`win-x64`、`win-arm64`），不要依赖构建机默认值。
5. OpenCV、OpenVINO、相机 SDK 等原生依赖要确认已进入输出目录，或在 `runtimes/win-x64/native` 下。

## 3. 框架依赖发布

```powershell
dotnet publish .\src\App\App.csproj -c Release -r win-x64 --self-contained false -o .\artifacts\publish
```

适用场景：客户端可以统一安装 .NET 运行时。交付时必须写清运行时版本和下载方式。

## 4. 发布前检查

1. `dotnet build -c Release` 无警告或警告已评估。
2. `dotnet test -c Release` 全部通过。
3. 发布目录包含所有原生 DLL、模型、配置模板、许可证文件。
4. 程序内路径基于 `AppContext.BaseDirectory`，不依赖当前工作目录。
5. 在含中文和空格的路径下启动验证。
6. 在只读安装目录下验证日志和配置写入可写目录。
7. 在干净虚拟机或未安装 SDK 的机器上完整走一遍安装、启动、核心功能、退出。

## 5. 常见问题定位

| 现象 | 优先排查 |
| --- | --- |
| 启动报缺少 `hostfxr`、`hostpolicy` | 运行时版本不匹配，或框架依赖发布但目标机没装运行时 |
| 找不到 `DllNotFoundException` | 原生库未复制、架构不匹配（x64/x86）、依赖的 VC++ 运行库缺失 |
| 本机正常、客户端崩溃 | 目标机 .NET 版本、系统版本、权限、区域设置、杀毒软件拦截 |
| 单文件发布后加载模型失败 | 原生库解压路径、临时目录权限、模型相对路径 |
| 构建结果与预期不一致 | 清理 `bin`、`obj` 后重试，确认没有旧产物残留 |
