# 片段：使用海康相机SDK读取Line0高低电平

## 解决什么问题

通过海康机器视觉相机SDK的只读属性 `LineStatusAll` 获取所有线路当前物理电平，并按位解析Line0、Line1、Line2等输入状态。读取线路状态不需要、也不应为了读取而修改 `LineMode`。

## 适用场景

- C#/.NET调用海康MVS `MvCameraControl.Net` 或项目内对应的 `MyCamera` 封装；
- 相机型号和固件暴露GenICam节点 `LineStatusAll`；
- 需要监听Line0输入高低电平，再由业务层决定是否触发识别；
- 不适用于没有 `LineStatusAll` 节点的相机型号，此时应查询该型号节点表或使用它支持的单线路状态节点。

## 代码片段

```csharp
// 片段：读取海康相机线路物理电平
// 说明：放在单台相机适配器中；camera是该相机自己的SDK句柄封装。
private static bool ReadLineHigh(MyCamera camera, int lineIndex)
{
    if (camera == null) throw new ArgumentNullException(nameof(camera));
    if (lineIndex < 0 || lineIndex > 63)
        throw new ArgumentOutOfRangeException(nameof(lineIndex));

    var status = new MyCamera.MVCC_INTVALUE_EX();
    int result = camera.MV_CC_GetIntValueEx_NET("LineStatusAll", ref status);
    if (result != MyCamera.MV_OK)
        throw new InvalidOperationException(
            "读取LineStatusAll失败，SDK错误码：0x" + result.ToString("X8"));

    long mask = 1L << lineIndex;
    return (status.nCurValue & mask) != 0;
}

// Line0：最低位；true表示当前物理高电平，false表示当前物理低电平。
bool line0High = ReadLineHigh(camera, 0);

// 业务有效极性必须单独定义。例如现场为低电平有效：
bool recognitionRequested = !line0High;
```

## 使用说明

1. 相机必须已经创建句柄并成功打开，之后才能读取GenICam节点；
2. 调用 `MV_CC_GetIntValueEx_NET("LineStatusAll", ref value)` 获取整数位图；
3. bit0对应Line0，bit1对应Line1，bit2对应Line2，以此类推；
4. 示例：返回值 `0x4`，二进制为 `100`，表示Line2高电平，Line1和Line0低电平；
5. 读取层只返回物理高低电平；业务层再根据NPN/PNP、常开/常闭及现场接线转换为“触发有效”；
6. 多相机监听时，每台相机使用自己的句柄、监听任务、状态字段、取消源和异常边界，不得共享一个Line0布尔变量；
7. 若同一相机SDK句柄的节点读写需要串行，只允许使用该相机自己的最小同步边界，禁止用跨相机全局锁。

## 注意事项

- 不要为了读取状态调用 `MV_CC_SetEnumValue_NET("LineMode", 0)`；`LineMode`是线路输入/输出模式配置，不是状态读取接口，节点不可写时还会返回访问错误；
- `LineStatusAll`中的1只代表物理高电平，不等于业务触发。低电平有效接线应使用 `!lineHigh`；
- 首次读取尚未成功或读取异常时，应使用不会误触发算法和结果输出的安全默认状态，并记录SDK错误码；
- 轮询周期应结合现场脉冲宽度确定。若脉冲可能短于轮询周期，应使用相机硬件触发、事件或锁存机制，不能假设轮询一定捕获；
- 主动取流和SDK帧回调是图像获取方式；`LineStatusAll`是线路状态读取，二者概念不同。不要让两种图像获取方式同时消费同一相机流。

## 来源与验证

- 来源：海康MVS SDK `LineStatusAll`整数节点用法及多相机项目实践；
- 适用版本或环境：海康MVS Windows SDK、C#/.NET、支持 `MV_CC_GetIntValueEx_NET` 的相机封装；
- 验证情况：Line0位掩码读取、低电平有效转换和多相机独立监听已在项目中验证；不同型号节点可用性需在目标相机上确认；
- 最后更新：2026-11-17。
