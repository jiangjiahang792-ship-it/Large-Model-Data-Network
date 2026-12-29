# WinForms 发布自动刷新与设计器构造

## 结论

WinForms 主窗体如果构造函数依赖运行时服务，Visual Studio 设计器可能无法实例化；应提供只初始化控件的公共无参设计时构造，正式运行继续使用依赖注入构造。若希望普通“生成解决方案”后同步固定发布目录，可在项目文件中增加带递归保护的 `AfterTargets="Build"` 发布目标。

## 适用场景

- .NET 8 WinForms 项目需要在 Visual Studio 中直接打开主窗体设计器；
- 项目希望普通生成后刷新固定的框架依赖发布目录；
- 不适用于需要每次编译都执行高成本自包含、单文件发布的项目，后者应改为显式发布配置。

## 背景

设计器不会提供 Socket、日志、图像算法等运行时依赖，直接调用依赖注入构造函数会导致设计器报错或空白。另一方面，`dotnet build` 默认只更新 `bin`，不会自动执行 `dotnet publish`，所以用户看到的固定发布目录会停留在旧版本。

## 做法

1. 为主窗体增加公共无参构造，只给只读运行时字段赋 `null!` 并调用 `InitializeComponent()`；不要在该构造中启动服务、读取配置或访问文件。正式组合根继续调用完整依赖注入构造。
2. 在 `.csproj` 中增加 `AfterTargets="Build"` 目标，条件排除 `DesignTimeBuild`，并用 `SkipAutoPublish=true` 和 `NoBuild=true` 调用 `Publish`，防止发布目标递归触发重新发布；若普通 Build 未生成对应 RID 产物，应在项目中声明 `RuntimeIdentifiers` 和 `RuntimeIdentifier`，或去掉 `NoBuild` 让发布目标自行构建。
3. 固定 `PublishDir` 到项目下的 `publish\主程序\`，同时提供一个同目录的发布配置，便于用户在 VS 的发布界面手动选择。客户端没有 .NET 运行时时，主项目和发布配置都应设置 `RuntimeIdentifier=win-x64`、`SelfContained=true`。
4. 检查解决方案的 `ProjectConfigurationPlatforms`：项目只支持 `x64` 时，`Any CPU`、`x64` 等解决方案配置必须映射到项目的 `x64`，否则 VS 可能显示项目“已跳过”。
5. 发布后检查目标目录主程序时间戳、自包含运行库（例如 `coreclr.dll`、`hostfxr.dll`）并执行无界面自测；不要只验证 `Compile`，因为 WinForms 资源和原生 DLL 可能未进入最终目录。

## 示例

```xml
<Target Name="AutoPublishAfterBuild"
        AfterTargets="Build"
        Condition="'$(DesignTimeBuild)' != 'true' and '$(SkipAutoPublish)' != 'true'">
  <MSBuild Projects="$(MSBuildProjectFullPath)"
           Targets="Publish"
           Properties="SkipAutoPublish=true;NoBuild=true;PublishDir=$(MSBuildProjectDirectory)\publish\主程序\" />
</Target>
```

## 注意事项

- 自动发布会增加普通生成耗时；自包含或单文件发布不要无条件挂在每次 Build 后面。
- 设计器构造不能调用任何依赖注入服务，事件处理器虽然可以绑定，但不能在设计时触发运行逻辑。
- 发布目录应使用客户端可部署的相对结构，运行时配置和日志写入用户可写目录，不要依赖开发机绝对路径。
- `NoBuild=true` 只适合紧跟在成功 Build 后的发布目标；显式发布命令仍应执行完整 Release 构建。
- 如果 Debug 和 Release 共用固定发布目录，上面的自动目标会把最后一次生成的配置同步进去。目录名、生成时间和功能自测通过都不能证明是 Release。交付目录宜仅由 Release 刷新，调试发布可分目录；如必须共用，交付前最后构建 Release 并核对实际文件。
- 排查速度差异时，先比对发布目录主程序 DLL 与两种构建产物的文件哈希，核对程序集配置、JIT 优化状态和原生依赖。用相同源码、输入与参数分进程回放，分开记录首轮、预热后各阶段及输出一致性；算法耗时不等于通信往返时间。

## 来源与验证

- 来源：.NET SDK MSBuild 目标机制与 WinForms 项目实践；
- 适用版本或环境：.NET 8、SDK 风格 WinForms、Visual Studio 2022；
- 验证情况：已在项目中通过 Debug/Release 构建、自动同步 `publish\主程序`、发布配置发布和无界面协议自测；设计器需在 Visual Studio 客户端现场打开确认；
- 后续验证：已发现固定发布目录主程序 DLL 与 Debug 产物一致，且禁用了 JIT 优化。同源同图离线复测确认逐像素重采样和预处理在 Release 下耗时更低；未据此推断历史进程路径或客户端往返提速幅度。
- 最后更新：2026-12-29。
