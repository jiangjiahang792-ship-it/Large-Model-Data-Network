# 问题：WinForms 设计器空白与高 DPI 异常

## 一、设计器打不开或控件不显示

### 现象

- 双击窗体，设计器只显示空白，或只显示部分控件。
- 设计器报错“未能加载文件或程序集”“构造函数抛出异常”。
- 运行时界面正常，但设计器里看不到布局。

### 常见原因

1. 控件在 `FormMain.cs` 的构造函数、`Load` 事件或业务代码里用 `new` 创建，没有写进 `.Designer.cs`。
2. `.Designer.cs` 里写了循环、条件、LINQ、lambda 或自定义方法调用，设计器无法解析。
3. 自定义控件的构造函数做了真实业务操作（读文件、连设备、读配置），设计时执行失败。
4. 设计器引用的第三方控件未安装或版本不匹配。
5. 窗体基类构造函数有副作用。

### 解决

1. 把所有布局控件的字段声明、`new`、属性赋值、`Controls.Add`、事件 `+=` 移到 `.Designer.cs`。
2. `.Designer.cs` 只保留设计器可解析的直线代码。
3. 自定义控件构造函数只做初始化，不在设计时访问硬件、数据库、文件。
4. 需要区分设计时与运行时，使用 `LicenseManager.UsageMode == LicenseUsageMode.Designtime` 或 `DesignMode`，但注意 `DesignMode` 在构造函数中不可靠，优先用 `LicenseManager`。
5. 确认第三方控件已安装、版本与项目引用一致。

### 验证

- 关闭并重新打开 Visual Studio，双击窗体，设计器能正常渲染。
- 修改控件属性后，设计器立即反映。
- 生成解决方案无错误。

## 二、高 DPI 缩放异常

### 现象

- 125% 或 150% 缩放下，控件重叠、文字被截断、按钮超出窗体。
- 多显示器之间拖动窗口，界面变模糊或布局错乱。
- 设计器里正常，客户机上错位。

### 解决

1. 窗体设置 `AutoScaleMode = AutoScaleMode.Dpi`，与项目其他窗体保持一致。
2. 使用 `TableLayoutPanel`、`FlowLayoutPanel`、`Dock`、`Anchor` 做自适应布局，避免绝对坐标堆叠。
3. 设置 `MinimumSize`，防止控件被挤压到不可用。
4. 在应用清单中声明 DPI 感知：

```xml
<?xml version="1.0" encoding="utf-8"?>
<assembly manifestVersion="1.0" xmlns="urn:schemas-microsoft-com:asm.v1">
  <application xmlns="urn:schemas-microsoft-com:asm.v3">
    <windowsSettings>
      <dpiAwareness xmlns="http://schemas.microsoft.com/SMI/2016/WindowsSettings">PerMonitorV2</dpiAwareness>
    </windowsSettings>
  </application>
</assembly>
```

5. 图片、图标准备多套尺寸，或使用矢量资源。
6. 字体不要写死像素大小，跟随系统缩放。

### 验证

- 在 100%、125%、150%、200% 缩放下分别启动，检查布局、文字、按钮。
- 多显示器不同 DPI 之间拖动窗口。
- 远程桌面、虚拟机环境下再验证一次。

## 三、界面线程异常

### 现象

- 后台线程更新控件时报“跨线程操作无效”。
- 关闭窗口后偶发 `ObjectDisposedException`。

### 解决

- 后台线程更新 UI 使用 `Invoke` 或 `BeginInvoke`，并检查 `IsDisposed`、`IsHandleCreated`。
- 关闭窗体时先取消后台任务，再释放资源。
- 高频刷新合并更新，避免每帧 `Invoke` 造成界面卡顿。

示例见 [WinForms 界面片段](../02_代码片段/WinForms界面.md)。

## 四、紧凑侧栏中说明换行后遮挡下一行

### 现象

- 缩窄固定侧栏后，普通字号正常，大字号下说明文字换成更多行，下面的按钮被分组裁掉。
- `GroupBox` 与嵌套 `TableLayoutPanel` 已设置 `AutoSize`，仍不能保证所有换行高度被正确预估。

### 解决

1. 核对说明 `Label.MaximumSize.Width` 与侧栏扣除分组边距、滚动条后的实际可用宽度，避免首选高度按较宽约束估算、实际布局却被压窄后再次换行。
2. 在设计器中把说明最大宽度限制在实际可用宽度内，保留标签自动高度；按钮按内容收缩，参数容器保留滚动。
3. 缩小默认窗口时同时检查自动缩放后的最小尺寸；首次加载可按所属显示器工作区限制窗口和最小尺寸，不能通过关闭DPI缩放解决。

### 验证

- .NET 8实际参数窗体在144DPI、9号与12号字体、默认和最小窗口下通过控件边界检查、末项滚动可达检查及离屏实画复核。
- 客户机其它DPI、多显示器切换与Visual Studio设计器交互未验证；离屏实画不能替代现场交互。

## 来源与验证

- 来源：WinForms 项目交付经验整理。
- 适用环境：.NET 6 及以上 WinForms，Windows 10/11。
- 验证情况：通用排查思路，具体表现随控件库和系统版本不同。
- 最后更新：2026-12-30
