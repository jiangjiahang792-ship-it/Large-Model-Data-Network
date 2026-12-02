# WinForms 界面片段

> 完整规范见 [CSharp开发规范](../01_代码规范/CSharp开发规范.md) 第 8、9 节。

## 1. 设计器文件骨架

**解决什么问题**：让所有布局控件都出现在 Visual Studio 设计器里，避免界面只能靠手写坐标维护。

**要点**：

- 窗体拆成 `FormMain.cs`（业务逻辑）和 `FormMain.Designer.cs`（控件声明、`InitializeComponent`）。
- 控件字段、`new`、属性赋值、`Controls.Add`、事件 `+=` 全部放在 `.Designer.cs`。
- `.Designer.cs` 里不写循环、条件、LINQ、lambda 和自定义方法调用，否则设计器可能打不开。

```csharp
// FormMain.Designer.cs（片段，省略其余控件）
partial class FormMain
{
    /// <summary>
    /// 设计器组件容器。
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
    /// 初始化界面控件；本方法由设计器维护，不放业务逻辑。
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
        this.lblStatus.TabIndex = 2;
        this.lblStatus.Text = "就绪";
        //
        // FormMain
        //
        this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Dpi;
        this.ClientSize = new System.Drawing.Size(800, 450);
        this.Controls.Add(this.btnStart);
        this.Controls.Add(this.txtModelPath);
        this.Controls.Add(this.lblStatus);
        this.MinimumSize = new System.Drawing.Size(640, 360);
        this.Name = "FormMain";
        this.Text = "YOLO 检测";
        this.ResumeLayout(false);
        this.PerformLayout();
    }
}
```

**注意**：只有确实无法静态设计的动态控件（按数据生成的行、动态图表）才允许在运行时创建，并写注释说明原因。

## 2. 后台线程安全更新界面

**解决什么问题**：推理、采集、文件读写都在后台线程，直接改控件会抛跨线程异常或访问已释放对象。

```csharp
/// <summary>
/// 后台线程收到一帧结果后，安全地刷新界面。
/// </summary>
/// <param name="frame">一帧检测结果，调用方保留所有权。</param>
private void OnFrameReady(FrameResult frame)
{
    // 窗体已关闭或句柄未创建时直接丢弃，避免访问已释放控件。
    if (IsDisposed || !IsHandleCreated)
    {
        return;
    }

    // 非 UI 线程时切回 UI 线程；使用 BeginInvoke 避免阻塞采集线程。
    if (InvokeRequired)
    {
        BeginInvoke(new Action<FrameResult>(OnFrameReady), frame);
        return;
    }

    lblStatus.Text = I18n.T("已处理 {0} 帧").Replace("{0}", frame.Index.ToString());
}
```

**注意**：关闭窗体时要先取消后台任务，再释放资源，防止回调落在已释放的控件上。

## 3. 应用当前语言

**解决什么问题**：切换语言后统一刷新窗体文本，避免逐处手改。

```csharp
/// <summary>
/// 把当前语言应用到本窗体的所有可见文本。
/// </summary>
private void ApplyLanguage()
{
    Text = I18n.T("YOLO 检测");
    btnStart.Text = I18n.T("开始检测");
    txtModelPath.PlaceholderText = I18n.T("请选择模型文件");
    lblStatus.Text = I18n.T("就绪");
}
```

**注意**：

- 所有用户可见文本都必须经过 `I18n.T`，键使用中文；设计器里的 `Text` 只作为默认中文兜底。
- `PlaceholderText` 需要 .NET 6 及以上；.NET Framework 4.8 请改用旁边的提示标签。
