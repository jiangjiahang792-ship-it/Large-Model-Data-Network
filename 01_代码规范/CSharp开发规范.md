# C#/.NET 开发规范（所有项目强制遵守）

> 版本：2.0（可移植快照，2026-11-10）
> 适用范围：所有 C#/.NET 项目，包括 WinForms 桌面程序、Web API、后台服务、类库、测试项目和工具项目。
> 文件位置：知识库 `01_代码规范/CSharp开发规范.md`；本文件为可移植副本，拷贝整个知识库文件夹即可带走。
> 同步说明：本副本来源于本机全局规范，修改规范时请同时更新本文件与全局配置，避免长期分叉。
> 语言要求：所有中文内容必须使用**简体中文**，不得出现繁体字、日文汉字或中英混杂的病句。

## 0. 规则优先级与硬性红线

### 0.1 优先级

当规则冲突时，按以下顺序执行：

1. 用户本次对话中的明确指令。
2. 本文件的硬性红线。
3. 项目根目录的 `AGENTS.md`、`项目约定.md`、架构决策文档。
4. 项目现有且一致的代码风格。
5. Microsoft 官方 C#/.NET 编码建议。
6. 开发者个人偏好。

### 0.2 硬性红线

以下规则不得以“项目原来就是这样写的”为由违反：

1. WinForms 的所有界面控件必须写入带 `.Designer.cs` 后缀的设计器文件，保证在 Visual Studio 设计器中可以看到布局。
2. 类、接口、属性、字段、方法都必须有中文注释；关键思路必须写明“为什么”。
3. 所有用户可见文本必须使用键值对做中英文切换，键为中文；`Control.Text` 默认显示中文。
4. 每次修改代码都必须写入任务记录文件，记录后再继续修改。
5. 所有中文必须是简体中文。
6. 必须考虑客户端真实运行环境，不能只保证开发机能运行。
7. 组件必须接口化、可替换、可扩展；按项目规模使用合适的设计模式，不把实现写死。
8. 常规代码修改直接执行，不要反复询问“是否同意”；只有涉及破坏性操作、需求歧义或外部资源时才确认。

## 1. 开工前预读规则（AI 强制执行）

修改任何代码之前，必须先完成以下步骤：

1. 阅读本文件。
2. 阅读项目根目录的 `README`、`AGENTS.md`、`项目约定.md`、架构说明、变更记录、任务记录。
3. 浏览相关目录，识别项目类型、目标框架、分层方式、依赖注入方式、日志方式、测试框架和现有命名习惯。
4. 找到并复用项目已有的工具类、扩展方法、异常类型、返回模型、配置读取方式和日志封装。
5. 查看本次需求相关的调用链，确认改动边界，避免只改表面而漏掉调用方。
6. 在任务记录文件中登记本次任务，再开始改代码。
7. 完成后执行与改动相关的构建、测试、格式化或静态检查；无法执行时必须说明原因和剩余风险。

禁止行为：

1. 未经要求大范围重构无关模块。
2. 删除或回滚用户已有改动。
3. 没有业务依据就引入新框架、新分层或新基础设施。
4. 为了让测试通过而削弱业务逻辑、跳过校验或吞掉异常。
5. 在日志、异常、测试数据、配置或提交内容中写入真实密钥、Token、密码、身份证号、手机号等敏感信息。
6. 把开发机绝对路径、本机环境变量或本机已安装的 SDK 当作客户端一定存在的条件。

## 2. 任务记录与执行方式

### 2.1 任务记录文件

- 优先使用项目现有的任务文件或变更记录。
- 没有时，在项目根目录创建 `任务记录.md`；如果项目已有 `docs/` 目录，则使用 `docs/任务记录.md`。
- 每次代码修改都必须追加一条记录，不能只改代码不记录。

推荐模板：

```markdown
## 2026-11-09 15:30

- 需求：修复模型路径包含中文时加载失败的问题。
- 变更文件：
  - `Services/ModelLoader.cs`
  - `Forms/FormMain.cs`
- 核心改动：统一通过 `Path.GetFullPath` 规范化路径，并在日志中输出规范化后的路径。
- 验证：`dotnet build` 通过；使用含中文的目录手动验证加载成功。
- 风险/待确认：客户端若使用只读安装目录，模型应放在可写的数据目录。
```

### 2.2 执行方式

1. 常规修改、重命名、补注释、补日志、调整界面：直接做，做完汇报，不逐项询问。
2. 需要先确认的情况：
   - 需求存在两种以上合理解释，且结果差异很大。
   - 操作会删除文件、覆盖用户未提交的改动、修改生产数据库或不可逆。
   - 需要真实硬件、密钥、许可证或外部账号。
3. 汇报使用简体中文，说明：
   - 修改了哪些文件。
   - 核心改动和原因。
   - 执行了哪些验证命令及结果。
   - 未验证的内容、原因和剩余风险。
   - 需要人工确认的业务假设。

## 3. 注释规范（强制）

### 3.1 注释覆盖范围

1. 每个类、接口、结构体、枚举：必须有 `/// <summary>` 说明职责、使用场景和生命周期。
2. 每个属性：必须说明含义、单位、取值范围、是否允许为空、是否线程安全。
3. 每个字段：必须说明用途；常量要说明单位或业务含义。
4. 每个方法：必须说明做什么、关键参数、返回值、可能抛出的异常、是否有副作用。
5. 每个事件、委托：必须说明触发时机和线程上下文。
6. 关键算法、性能取舍、兼容性处理、临时规避方案：必须写块注释说明“为什么这样做”。

### 3.2 注释质量

1. 注释解释意图和约束，不重复代码字面意思。
2. 禁止“这是一个方法”“获取值”这类无信息注释。
3. 公共 API 使用完整 XML 注释，便于生成文档和 IDE 提示。
4. 私有成员至少有一行中文说明；不要因为“私有”就完全裸写。
5. 修改代码时同步修改注释，不保留过期注释。
6. `TODO` 必须写清楚原因、负责人或后续处理方向。

示例：

```csharp
/// <summary>
/// YOLO 推理引擎的统一抽象，便于在 OpenVINO、ONNX Runtime 等实现之间切换。
/// 实现类必须线程安全，且不得在 UI 线程执行同步推理。
/// </summary>
public interface IInferenceEngine : IDisposable
{
    /// <summary>
    /// 对单张图像执行推理。
    /// </summary>
    /// <param name="image">BGR 三通道图像，调用方保留所有权，本方法不得释放。</param>
    /// <param name="cancellationToken">取消令牌。</param>
    /// <returns>检测结果集合；没有目标时返回空集合，不返回 null。</returns>
    Task<IReadOnlyList<DetectionResult>> InferAsync(
        Mat image,
        CancellationToken cancellationToken);
}

/// <summary>
/// 推理线程数；0 表示由 OpenVINO 运行库自动决定。
/// </summary>
private readonly int _inferenceThreads;
```

## 4. 命名与格式

### 4.1 命名

| 对象 | 规则 | 示例 |
| --- | --- | --- |
| 命名空间 | PascalCase | `Company.Product.Module` |
| 类、记录、结构体 | PascalCase | `OrderService` |
| 接口 | `I` + PascalCase | `IOrderRepository` |
| 方法 | PascalCase | `CreateOrderAsync` |
| 属性 | PascalCase | `CreatedAt` |
| 公共字段 | PascalCase，尽量避免 | `DefaultTimeout` |
| 私有字段 | `_camelCase` | `_orderRepository` |
| 局部变量 | camelCase | `orderItems` |
| 参数 | camelCase | `cancellationToken` |
| 常量 | PascalCase | `MaxRetryCount` |
| 枚举类型 | PascalCase | `OrderStatus` |
| 枚举成员 | PascalCase | `PendingPayment` |
| 泛型参数 | `T` 或 `T` + 语义 | `TEntity` |
| WinForms 控件 | 类型前缀 + 语义 | `btnStart`、`txtModelPath`、`dgvResults` |

补充要求：

1. 名称表达业务含义，不使用无意义缩写。
2. 布尔值使用肯定语义：`isEnabled`、`hasPermission`、`canRetry`。
3. 集合使用复数：`orders`、`customerIds`。
4. 异步方法以 `Async` 结尾，事件处理器等框架约定除外。
5. 不用 `Manager`、`Helper`、`Util` 掩盖职责；确实需要时说明具体职责。
6. 避免长期使用 `data`、`info`、`obj`、`temp` 作为变量名。
7. 标识符使用英文；注释、日志、界面文本使用简体中文。

### 4.2 格式

1. 文件编码 UTF-8（无 BOM 或带 BOM 均可，但同一项目保持一致）。
2. 使用 4 个空格缩进，不使用 Tab。
3. 每行建议不超过 120 个字符。
4. 使用文件范围命名空间。
5. 大括号独占一行，遵循 C# 常见风格。
6. 删除无用 `using`，不保留大段注释掉的旧代码。
7. `var` 仅在右侧类型明显时使用，否则写明确类型。
8. 成员顺序：常量/静态只读字段 → 私有字段 → 构造函数 → 公共属性 → 公共方法 → 受保护方法 → 私有方法 → 嵌套类型。
9. 若项目已有 `.editorconfig` 或统一格式，跟随项目，避免全文件重排。

## 5. 类型设计与可扩展性（接口化、可插拔）

### 5.1 设计原则

1. 单一职责：一个类只做一件事，职责变化的原因只有一个。
2. 面向接口：相机、推理、通信、存储、算法、日志、配置等易变部分必须抽象为接口。
3. 依赖倒置：上层业务依赖抽象，不直接依赖具体实现。
4. 组合优于继承：优先通过组合和注入复用能力。
5. 开闭原则：新增实现时尽量不改调用方代码。
6. 接口隔离：接口小而专，不堆砌无关方法。
7. 不要为每个类机械创建接口；只有存在替换、隔离测试、跨层依赖或插件化需求时才建接口。

### 5.2 可插拔结构

推荐把易变能力拆成接口，在组合根集中创建：

```csharp
/// <summary>
/// 图像来源抽象，用于在相机、视频文件、图片目录之间切换。
/// </summary>
public interface IImageSource : IDisposable
{
    /// <summary>
    /// 获取下一帧；没有更多数据时返回 null。
    /// </summary>
    Task<Mat?> GrabAsync(CancellationToken cancellationToken);
}

/// <summary>
/// 检测结果输出抽象，用于在界面、数据库、PLC、HTTP 之间切换。
/// </summary>
public interface IResultPublisher
{
    /// <summary>
    /// 发布一批检测结果。
    /// </summary>
    Task PublishAsync(IReadOnlyList<DetectionResult> results, CancellationToken cancellationToken);
}
```

组合根示例：

```csharp
var services = new ServiceCollection();
services.AddSingleton<IImageSource, HikCameraSource>();
services.AddSingleton<IInferenceEngine, OpenVinoYoloEngine>();
services.AddSingleton<IResultPublisher, PlcResultPublisher>();
services.AddSingleton<MainPresenter>();
```

要求：

1. 新增一种相机或推理后端时，只新增实现类并在组合根注册，不修改业务流程。
2. 通过配置选择实现，不把类型名写死在业务代码里。
3. 服务生命周期必须匹配依赖特征，禁止单例依赖 Scoped 服务。
4. 小型工具项目可以不引入 DI 容器，但必须在入口集中创建对象，不能在业务代码里到处 `new`。

## 6. 空值、异步、异常、日志

### 6.1 空值

1. 新项目必须启用 Nullable Reference Types。
2. 不随意使用 `!` 空值抑制运算符。
3. 外部输入、数据库结果、配置项、第三方返回值必须做空值处理。
4. 公共入口优先使用 `ArgumentException.ThrowIfNullOrWhiteSpace` 等守卫。
5. 查询集合返回空集合，不返回 null。
6. 不用空字符串表达缺失值，除非外部协议明确要求。

### 6.2 异步

1. I/O 操作使用异步 API。
2. 异步方法以 `Async` 结尾。
3. `CancellationToken` 放在参数列表最后，并继续向下游传递。
4. 禁止 `.Result`、`.Wait()`、`GetAwaiter().GetResult()` 阻塞异步代码。
5. 库代码可使用 `ConfigureAwait(false)`；ASP.NET Core 应用代码通常不需要。
6. `async void` 只用于事件处理器，且必须内部 `try/catch`，防止异常导致进程崩溃。
7. UI 线程只做界面更新；推理、图像处理、文件读写、网络请求放到后台线程。

### 6.3 异常

1. 参数错误使用标准异常：`ArgumentException`、`ArgumentNullException`、`ArgumentOutOfRangeException`。
2. 业务规则失败使用项目统一的业务异常或 `Result<T>`。
3. 只捕获能够处理的异常。
4. 捕获后必须恢复、转换、记录并重新抛出，禁止静默吞掉。
5. 使用 `throw;` 保留堆栈，不使用 `throw ex;`。
6. 边界层（UI、API、后台任务入口）统一兜底，记录完整上下文。
7. 异常信息不得包含密码、密钥、Token、完整证件号等敏感数据。

### 6.4 日志

1. 使用结构化日志，不使用字符串拼接。
2. 日志模板使用稳定字段名，例如 `OrderId`、`DeviceId`。
3. 关键业务节点记录日志：启动、初始化、连接、状态变化、失败、重试、退出。
4. 高频循环内谨慎打日志；必要时限流或采样。
5. 日志级别：

| 级别 | 使用场景 |
| --- | --- |
| Trace | 极细粒度诊断，默认关闭 |
| Debug | 开发和排障信息 |
| Information | 正常关键业务事件 |
| Warning | 可恢复异常、外部依赖短暂失败 |
| Error | 当前操作失败，需要关注 |
| Critical | 系统不可用、数据损坏、安全事故 |

6. 客户端日志必须落盘到可写目录，并带滚动、保留天数和大小上限。

## 7. 配置、数据访问、Web API、安全

### 7.1 配置

1. 使用 Options Pattern 绑定配置，配置类命名为 `{Feature}Options`。
2. 配置类包含校验规则，启动时尽早失败。
3. 密钥不提交到仓库，使用环境变量、用户机密或密钥管理服务。
4. 配置键名保持稳定，修改时考虑兼容和迁移。
5. 客户端配置放在可写的数据目录，不放在只读安装目录。

### 7.2 数据访问

1. 数据访问逻辑放在 Infrastructure 或 Repository 层，不散落在控制器和界面代码中。
2. 避免 N+1 查询。
3. 修改数据时明确事务边界。
4. 外部输入不得直接拼接 SQL，必须参数化查询或 ORM 参数绑定。
5. 数据库时间统一使用 UTC，展示层再转换为本地时区。
6. 大结果集使用分页或流式读取，不一次性加载到内存。

### 7.3 Web API

1. Controller 保持薄层，只做协议适配、参数接收、状态码转换。
2. 业务逻辑放在 Application 或 Domain 层。
3. 路由使用资源语义，避免动词堆叠。
4. 请求和响应使用明确 DTO，不直接暴露数据库实体。
5. 对外 API 返回统一错误结构。
6. 使用模型验证，不把无效请求传入业务层。
7. 分页、排序、过滤参数设置默认值和上限。

### 7.4 安全

1. 所有外部输入默认不可信。
2. 权限校验必须在服务端执行，不能只放在前端。
3. 防止 SQL 注入、命令注入、路径穿越、反序列化攻击和 SSRF。
4. 上传文件校验大小、扩展名、内容类型和存储路径。
5. 敏感操作增加审计日志。
6. 对外错误信息不暴露堆栈、SQL、内部路径、密钥或供应商细节。
7. 使用成熟加密库，不自行设计加密算法。
8. 客户端不硬编码密钥；许可证和激活信息按厂商要求保护。

## 8. WinForms 专项（强制）

### 8.1 控件必须写在 `.Designer.cs`

1. 窗体采用 `partial class` 拆分：`FormMain.cs` 放逻辑，`FormMain.Designer.cs` 放控件声明和 `InitializeComponent()`。
2. 所有需要在设计器中看到布局的控件，必须在 `.Designer.cs` 中声明字段、实例化、设置属性，并通过 `Controls.Add` 加入容器。
3. 禁止在窗体的构造函数、`Load` 事件或业务代码中用 `new Button()`、`new TextBox()` 等方式创建布局控件。
4. 只有确实无法静态设计的动态控件（如按数据生成的行、动态图表）才允许运行时创建；必须在注释中说明原因，并保证设计器仍能正常打开。
5. `.Designer.cs` 只放设计器可解析的代码：字段声明、`new`、属性赋值、`SuspendLayout`/`ResumeLayout`、`Controls.Add`、事件 `+=`。
6. 禁止在 `.Designer.cs` 中写循环、条件判断、LINQ、lambda、复杂表达式或自定义方法调用，否则设计器可能无法加载。
7. 事件处理逻辑写在主 `.cs` 文件，设计器只负责绑定事件。
8. 修改界面后，必须用 Visual Studio 设计器打开验证，并执行构建验证。

示例：

```csharp
// FormMain.Designer.cs
partial class FormMain
{
    /// <summary>
    /// 设计器生成的组件容器。
    /// </summary>
    private System.ComponentModel.IContainer components = null;

    /// <summary>
    /// 开始检测按钮。
    /// </summary>
    private System.Windows.Forms.Button btnStart;

    /// <summary>
    /// 模型路径输入框。
    /// </summary>
    private System.Windows.Forms.TextBox txtModelPath;

    /// <summary>
    /// 状态显示标签。
    /// </summary>
    private System.Windows.Forms.Label lblStatus;

    /// <summary>
    /// 释放设计器资源。
    /// </summary>
    protected override void Dispose(bool disposing)
    {
        if (disposing && (components != null))
        {
            components.Dispose();
        }

        base.Dispose(disposing);
    }

    /// <summary>
    /// 初始化界面控件；本方法由设计器维护，不要放入业务逻辑。
    /// </summary>
    private void InitializeComponent()
    {
        this.btnStart = new System.Windows.Forms.Button();
        this.txtModelPath = new System.Windows.Forms.TextBox();
        this.lblStatus = new System.Windows.Forms.Label();
        this.SuspendLayout();
        //
        // btnStart
        //
        this.btnStart.Location = new System.Drawing.Point(12, 12);
        this.btnStart.Name = "btnStart";
        this.btnStart.Size = new System.Drawing.Size(100, 30);
        this.btnStart.TabIndex = 0;
        this.btnStart.Text = "开始检测";
        this.btnStart.UseVisualStyleBackColor = true;
        this.btnStart.Click += new System.EventHandler(this.btnStart_Click);
        //
        // txtModelPath
        //
        this.txtModelPath.Location = new System.Drawing.Point(12, 56);
        this.txtModelPath.Name = "txtModelPath";
        this.txtModelPath.Size = new System.Drawing.Size(400, 23);
        this.txtModelPath.TabIndex = 1;
        //
        // lblStatus
        //
        this.lblStatus.AutoSize = true;
        this.lblStatus.Location = new System.Drawing.Point(12, 92);
        this.lblStatus.Name = "lblStatus";
        this.lblStatus.Size = new System.Drawing.Size(40, 17);
        this.lblStatus.TabIndex = 2;
        this.lblStatus.Text = "就绪";
        //
        // FormMain
        //
        this.ClientSize = new System.Drawing.Size(800, 450);
        this.Controls.Add(this.btnStart);
        this.Controls.Add(this.txtModelPath);
        this.Controls.Add(this.lblStatus);
        this.Name = "FormMain";
        this.Text = "YOLO 检测";
        this.ResumeLayout(false);
        this.PerformLayout();
    }
}
```

### 8.2 布局与显示

1. 使用 `TableLayoutPanel`、`FlowLayoutPanel`、`Dock`、`Anchor` 做自适应布局，避免绝对坐标堆叠。
2. 设置 `AutoScaleMode = AutoScaleMode.Dpi` 或与项目一致的缩放模式，并在 100%、125%、150%、200% DPI 下检查。
3. 设置窗体 `MinimumSize`，防止控件被挤压到不可用。
4. 控件命名使用英文类型前缀；`Text` 属性默认显示简体中文。
5. 所有用户可见文本通过国际化服务获取，不在设计器中写死英文。
6. 长文本使用 `AutoEllipsis` 或换行，避免撑破布局。
7. 数据量大的表格使用 `VirtualMode`，不要在 UI 线程逐行添加。
8. 高频刷新界面使用双缓冲，合并刷新，避免闪烁和卡顿。

### 8.3 线程与生命周期

1. 后台线程更新 UI 必须使用 `Control.Invoke` 或 `BeginInvoke`。
2. 关闭窗体时取消后台任务并等待其结束，避免访问已释放控件。
3. 使用 `using` 或 `Dispose` 释放 `Mat`、`Bitmap`、文件流、相机句柄等资源。
4. 防止重复启动；需要单实例时使用互斥量。
5. UI 线程异常统一兜底，记录日志并提示用户，不让程序直接退出。

## 9. 国际化（键值对，键为中文）

### 9.1 基本规则

1. 所有用户可见文本必须使用键值对，禁止在代码和设计器中散落硬编码字符串。
2. 键使用中文原文，例如 `"开始检测"`、`"请选择模型文件"`。
3. 默认语言为简体中文；中文资源同时作为兜底。
4. 英文资源按同一组中文键翻译。
5. 缺失键时记录日志并回退显示中文键，不能显示空白或乱码。
6. 带占位符的文本使用 `{0}`、`{1}`，不要用字符串拼接。
7. 切换语言后刷新所有窗体文本，不要求重启程序。

### 9.2 资源文件

推荐使用 JSON 或 RESX；使用 JSON 时保持 UTF-8：

```json
// zh-CN.json
{
  "开始检测": "开始检测",
  "请选择模型文件": "请选择模型文件",
  "已处理 {0} 张图片": "已处理 {0} 张图片"
}
```

```json
// en-US.json
{
  "开始检测": "Start",
  "请选择模型文件": "Please select a model file.",
  "已处理 {0} 张图片": "Processed {0} image(s)."
}
```

### 9.3 代码封装

```csharp
/// <summary>
/// 国际化文本服务；键使用中文，默认语言为简体中文。
/// </summary>
public static class I18n
{
    /// <summary>
    /// 当前语言的资源字典。
    /// </summary>
    private static IReadOnlyDictionary<string, string> _current = Load("zh-CN.json");

    /// <summary>
    /// 获取指定中文键对应的文本；缺失时回退为键本身。
    /// </summary>
    public static string T(string key)
    {
        if (_current.TryGetValue(key, out var text))
        {
            return text;
        }

        Debug.WriteLine($"缺少语言键：{key}");
        return key;
    }

    /// <summary>
    /// 切换语言；culture 以 en 开头时使用英文，否则使用简体中文。
    /// </summary>
    public static void SetLanguage(string culture)
    {
        _current = culture.StartsWith("en", StringComparison.OrdinalIgnoreCase)
            ? Load("en-US.json")
            : Load("zh-CN.json");
    }
}
```

窗体刷新：

```csharp
/// <summary>
/// 应用当前语言到本窗体所有文本。
/// </summary>
private void ApplyLanguage()
{
    Text = I18n.T("YOLO 检测");
    btnStart.Text = I18n.T("开始检测");
    lblStatus.Text = I18n.T("就绪");
}
```

## 10. 性能与运行效率

1. 先保证正确性和可读性，再优化性能；优化前必须有 `Stopwatch`、日志、Profiler 或压测数据作为依据。
2. UI 线程不做耗时操作：图像解码、推理、文件保存、网络请求全部异步或放到后台线程。
3. 高频路径减少内存分配：
   - 复用 `Mat`、`byte[]`、`StringBuilder`。
   - 大缓冲使用 `ArrayPool<byte>`。
   - 避免在循环内使用 LINQ、闭包、装箱和字符串拼接。
4. 图像处理：
   - 只在必要时 `Clone`，及时 `Dispose`，防止非托管内存泄漏。
   - 先缩小 ROI 或降采样，再推理。
   - 多路图像可并行处理，但限制并发度，避免线程数超过 CPU 核数。
5. 批量更新 UI：把多帧结果合并后一次刷新，避免每帧 `Invoke`。
6. I/O：
   - 使用异步 API。
   - 批量写入，减少小文件和高频落盘。
   - 日志异步或限流，避免拖慢主流程。
7. 启动优化：
   - 延迟加载非首屏模块。
   - 并行初始化互不依赖的组件。
   - 显示启动进度，避免用户误以为卡死。
8. 数据库和网络：
   - 复用连接。
   - 设置合理超时。
   - 重试使用指数退避，并限制次数。
9. 缓存必须有容量上限、过期策略和失效机制。
10. 大数据量场景避免一次性 `ToList()` 或全量加载。
11. 多相机实时采集必须按相机隔离：每台相机独立注册回调、独立帧槽/队列、独立处理状态和异常边界；禁止共用可覆盖身份的回调状态，禁止用全局锁串行化多台相机完整流程。
12. 高频相机显示采用“每相机最新帧 + UI合并唤醒”，不得逐帧向单一UI消息队列投递历史画面。
13. 算法最终判定后，结果IO/PLC信号置位或提交必须先于图像缩放、ROI绘制和界面发布；显示层失败不得阻止业务信号。
14. 不轻易加锁：先用单所有者、不可变快照、`Interlocked`和线程安全队列减少共享状态；确需加锁时保持范围最小，锁内禁止相机SDK、算法、文件、网络、UI、日志落盘、`await`及任务等待。

## 11. 客户端运行环境与部署（不能只在本机跑）

### 11.1 运行环境确认

1. 先确认客户端操作系统版本、CPU 架构、内存和磁盘空间。
2. .NET 8 不支持 Windows 7；如果客户端仍有 Windows 7，必须提前评估改用 .NET Framework 4.8 或其他兼容方案，不能默认按开发机环境开发。
3. 默认目标为 Windows 10/11 x64；ARM 设备需单独验证。
4. 确认客户端是否允许安装 .NET 运行时；不允许时使用自包含发布。
5. 确认客户端是否离线、是否有防火墙、杀毒软件或域策略限制。

### 11.2 依赖与原生库

1. 明确所有原生依赖：`OpenCvSharpExtern.dll`、OpenVINO 运行库、VC++ 运行库、相机 SDK、模型文件、许可证文件。
2. 发布时确认原生 DLL 已复制到输出目录或 `runtimes/win-x64/native`。
3. 自包含发布示例：

```powershell
dotnet publish -c Release -r win-x64 --self-contained true `
  -p:PublishSingleFile=true `
  -p:IncludeNativeLibrariesForSelfExtract=true
```

4. 单文件发布要验证原生库能否被正确解压和加载。
5. 模型、配置、许可证文件使用相对路径或 `AppContext.BaseDirectory`，不要使用开发机绝对路径。
6. 安装目录可能只读：日志、缓存、用户配置写入 `%LOCALAPPDATA%\<公司>\<产品>`，不写 `Program Files`。

### 11.3 路径与区域

1. 支持含中文和空格的安装路径；必须实际测试 OpenCV/OpenVINO 在中文路径下能否加载模型。
2. 使用 `Path.Combine`，不要手拼路径分隔符。
3. 注意 Windows 长路径限制；必要时启用长路径支持或缩短目录层级。
4. 不依赖开发机的当前工作目录；快捷方式启动时当前目录可能不同。
5. 日期、时间、数字、货币按客户端区域设置显示；内部存储统一使用 UTC 和固定格式。
6. 文件编码统一 UTF-8；读取旧文件时明确兼容 GBK 等编码。
7. 高 DPI、多显示器、不同缩放比例下检查界面布局。

### 11.4 稳定性

1. 全局异常捕获：`Application.ThreadException`、`AppDomain.UnhandledException`、`TaskScheduler.UnobservedTaskException`。
2. 崩溃时记录日志、系统版本、程序版本和关键配置，便于现场排查。
3. 关键操作失败时给出中文提示，不直接弹英文异常堆栈。
4. 防止重复启动、误触和长期运行内存增长。
5. 发布前在干净的客户端环境或虚拟机上做一次完整安装验证。

## 12. 测试与验证

1. 单元测试覆盖核心业务规则、边界条件和异常路径。
2. 集成测试覆盖数据库、缓存、消息队列、外部服务适配和 API 合约。
3. 回归修复必须补充“先失败、修复后通过”的测试。
4. 测试命名：`被测方法_场景_预期结果`。
5. 测试数据小而明确，不共享可变状态，不访问真实生产服务。
6. 时间、随机数、当前用户、外部服务通过抽象或测试替身控制。
7. 界面相关改动至少做一次手工检查：设计器能打开、控件可见、中文显示正常、缩放正常、关闭无异常。
8. 无法运行测试或构建时，必须说明原因和风险，不能假装已验证。

## 13. 代码审查清单

提交前逐项检查：

1. 是否符合项目现有结构和命名习惯。
2. 是否存在无关格式化、无关重构或大面积移动文件。
3. 类、接口、属性、字段、方法是否都有中文注释。
4. WinForms 控件是否都在 `.Designer.cs` 中，设计器能否正常打开。
5. 所有 `Control.Text` 是否显示中文，是否通过国际化键获取。
6. 中英文资源键是否为中文，缺失键是否有回退。
7. 是否处理了空值、异常、取消和边界条件。
8. 是否传递 `CancellationToken`，是否存在同步阻塞异步代码。
9. 是否有必要日志，且没有泄露敏感信息。
10. 是否存在重复查询、N+1、频繁分配或明显低效循环。
11. 易变组件是否接口化、可替换，是否存在写死的实现。
12. 客户端依赖、原生库、路径、权限、离线环境是否验证。
13. 是否新增或更新了相关测试。
14. 是否更新任务记录、配置示例或迁移说明。
15. 是否能通过构建、测试和静态检查。

## 14. Git 与提交规范

1. 一个提交只做一类事情。
2. 提交信息使用清晰动词开头：`Add`、`Fix`、`Update`、`Refactor`。
3. 不提交临时文件、构建产物、日志、密钥和个人 IDE 配置。
4. 修改公共 API、数据库结构或配置项时，在提交说明中写明影响。
5. 不使用强制推送覆盖他人历史，除非团队明确同意。
6. 提交前确认没有把本机绝对路径、测试密钥或调试代码带进去。

## 15. 推荐 .editorconfig

项目根目录建议添加：

```ini
root = true

[*]
charset = utf-8
end_of_line = crlf
insert_final_newline = true
trim_trailing_whitespace = true

[*.cs]
indent_style = space
indent_size = 4
max_line_length = 120

dotnet_sort_system_directives_first = true
dotnet_separate_import_directive_groups = false

csharp_style_namespace_declarations = file_scoped:suggestion
csharp_style_var_for_built_in_types = true:suggestion
csharp_style_var_when_type_is_apparent = true:suggestion
csharp_style_var_elsewhere = false:suggestion
csharp_style_expression_bodied_properties = true:suggestion
csharp_style_expression_bodied_methods = false:suggestion

dotnet_style_qualification_for_field = false:suggestion
dotnet_style_qualification_for_property = false:suggestion
dotnet_style_qualification_for_method = false:suggestion
dotnet_style_qualification_for_event = false:suggestion
```

## 16. 开发前提示词模板

新项目或新任务开头可以直接使用：

```text
请先阅读并严格遵守全局《C#/.NET 开发规范》，以及项目根目录的 AGENTS.md、项目约定和现有文档。
开始编码前，先熟悉项目结构、命名风格、依赖注入方式、日志方式、测试框架和客户端部署环境。
实现时保持改动范围最小，优先复用现有模式，不做无关重构。

必须遵守：
1. WinForms 控件全部写入 .Designer.cs，保证设计器可见。
2. 类、接口、属性、字段、方法都要有中文注释，关键思路写明原因。
3. 界面文本使用中文键的键值对，Control.Text 默认显示中文。
4. 代码接口化、可插拔、可扩展，按规模使用设计模式。
5. 考虑运行效率和客户端真实环境，不能只保证开发机可运行。
6. 每次修改都记录到任务文件，然后直接修改，不要反复询问是否同意。
7. 所有中文使用简体中文。

完成后运行相关构建和测试，并说明修改文件、核心改动、验证结果、剩余风险和需要人工确认的假设。
```

## 17. 例外处理

规范服务于项目，而不是替代判断。允许例外，但必须在任务记录或代码审查中说明原因：

1. 外部框架或平台强制要求不同写法。
2. 兼容历史系统或第三方协议。
3. 性能数据证明需要偏离常规可读写法。
4. 项目已有成熟约定与本文件不同，且不涉及硬性红线。
5. 短期修复生产故障，后续必须补清理任务。

例外不等于放弃注释、任务记录和简体中文要求；这些基础要求始终有效。
