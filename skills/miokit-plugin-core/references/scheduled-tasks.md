# 节点定时任务

让节点在指定时刻或按周期执行时，实现 `ISchedulerFeature`，把节点挂到插件子树。
每个节点同时只有一条生效规则。宿主负责计时、恢复配置和摘树清理，插件运行后才会触发。
宿主退出后不会为任务唤醒电脑或启动插件。

节点定时任务由 `MioKit.Sdk` 1.3.3 引入。使用时将 `plugin.json` 的 `minSdkVersion` 设为
`1.3.3` 或更高版本，并核对[项目还原的包](nuget.md#新增能力与包版本查询)和目标宿主。
宿主需提供 `IScheduleService`，搜索菜单另需 `MioKit.Extensions` 中的 `ScheduleAction`。
这些类型都使用 `using MioKit.Sdk;`。

## 给节点加定时入口

下面的提醒节点由插件创建，用户可在设置中心的「通用 → 定时任务」中设置时间。
按[节点身份约定](plugin-core.md#const-常量)在插件常量类中定义稳定的节点 ID 和类型 GUID。

```csharp
using MioKit.Sdk;

public sealed class ReminderNode : MioObject, IMemoryNodeFeature, ISchedulerFeature
{
    private readonly IToastService _toasts;

    public ReminderNode(string id, IToastService toasts) : base(id)
    {
        Name = "休息提醒";
        _toasts = toasts;
    }

    public override Guid MioType => MyPluginConst.ReminderNodeType;

    public Task OnScheduledAsync(ScheduledNodeContext context, CancellationToken token)
    {
        token.ThrowIfCancellationRequested();
        _toasts.Show($"该休息了，原定时间 {context.ScheduledAt.ToLocalTime():HH:mm}");
        return Task.CompletedTask;
    }
}
```

在插件的 `InitializeCoreAsync` 中创建一次内存节点，将它放在插件下面。
此时插件尚未接入根树，启动时子节点会随插件一起[挂树](nodes-and-tree.md)。
此例使用插件自己的 [Toast 服务](toast.md)。

```csharp
var toasts = Context.GetRequiredService<IToastService>();
new ReminderNode(MyPluginConst.ReminderNodeId, toasts).SetParent(this);
```

仅需定时执行时，可省略搜索和 `IInvokeFeature`。需要手动执行时再实现 `InvokeAsync`。
两个入口可能并发，访问共享数据时由插件协调。

## 选择用户入口和存储方式

`ISchedulerFeature.SchedulerOptions` 默认为 `SchedulerOptions.Default`，包含下列三个独立标记。
每种节点类型应返回固定组合，开关某条规则用 `ScheduleInfo.Enabled`。

| 标记 | 效果 |
|---|---|
| `Settings` | 在定时任务设置页列出挂树节点，包括不可搜索的节点。 |
| `SearchAction` | 允许从搜索结果的 Alt 菜单直达编辑器。须由节点主动提供操作。 |
| `Persistence` | 将配置保存到 EAV，重新挂树时优先恢复已保存的规则。 |

例如，只允许设置页编辑且修改仅在内存中生效，声明
`public SchedulerOptions SchedulerOptions => SchedulerOptions.Settings;`。
插件自行安排计时可用 `SchedulerOptions.None`，隐藏两个用户入口并关闭持久化。
此时仍可在节点构造函数中用 `this.SetActiveSchedule(rule)` 提供初始规则。

要显示「设置定时触发」，让搜索结果的 `OwnerObject` 同时实现 `ISchedulerFeature` 和
[`IResultActionProviderFeature`](result-action.md)。下面假定启用了 `SearchAction`。
已有操作列表时追加该单例，保留其他菜单项。

```csharp
public ValueTask<IEnumerable<ISearchResultAction>> GetActionAsync(SearchResult result) =>
    ValueTask.FromResult<IEnumerable<ISearchResultAction>>([ScheduleAction.Instance]);
```

仅开放 `SearchAction` 也能直达该节点的编辑器。打开编辑器不会修改规则。

## 设置时间

下面给已挂树节点设置工作日早上九点执行。只在用户要求应用配置时保存，避免每次启动都覆盖用户设置。

```csharp
static async Task ConfigureAsync(ISchedulerFeature node, CancellationToken token)
{
    var rule = new ScheduleInfo
    {
        Trigger = new CronTrigger("0 9 * * MON-FRI", "China Standard Time"),
        Timeout = TimeSpan.FromMinutes(2),
        CatchUpWindow = TimeSpan.FromMinutes(10)
    };
    await node.SetScheduleAsync(rule, token);
}
```

`ScheduleInfo.Trigger` 必填，`Enabled` 默认开启。按时间含义选一种触发器。

| 触发器 | 执行时间 |
|---|---|
| `OnceTrigger(DateTimeOffset DueAt)` | 未来某个绝对时刻执行一次。重新挂树时已过期就跳过。 |
| `DelayTrigger(TimeSpan Delay)` | 延迟一段正时长后执行一次。每次重新挂树都会重新倒计时。 |
| `IntervalTrigger(TimeSpan Interval)` | 经过一个完整的正间隔后首次执行，随后按原节拍推进。重新挂树时重新起算。 |
| `DailyTrigger(TimeOnly Time, string TimeZoneId)` | 指定时区每天的本地时间。 |
| `WeeklyTrigger(DayOfWeek Day, TimeOnly Time, string TimeZoneId)` | 指定时区每周某天的本地时间。 |
| `CronTrigger(string Expression, string TimeZoneId)` | Cronos 五段表达式（分、时、日、月、星期），六段时在最前面加秒。 |

每天和每周的规则跳过夏令时不存在的时刻，重复时刻只取第一次。时区 ID 必须能由系统识别。
每隔 25 分钟提醒一次用 `new IntervalTrigger(TimeSpan.FromMinutes(25))`。
Cron 的 `*/25 * * * *` 在每小时的第 0、25、50 分钟执行，跨小时只间隔 10 分钟。

## 保存、临时覆盖与重新计时

`SchedulerExtension.ScheduleProperty` 存放偏好，`ActiveScheduleProperty` 存放当前内存规则。
启用 `Persistence` 时，`IMemoryNodeFeature` 也能恢复偏好。保持全局唯一的节点 ID、
`MioType` 和插件归属稳定，宿主自动加载定时配置，无需加入 `PreloadPropertySource`。

| 目的 | 写法与约束 |
|---|---|
| 读取生效值和已保存值 | `node.GetActiveSchedule()` 读内存。挂树后用 `await node.GetScheduleAsync()` 读偏好，`GetSchedule()` 只适合已加载的值。 |
| 应用或清除 | 挂树后 `await node.SetScheduleAsync(rule, token)`。启用持久化时先保存再生效，否则只改内存。传 `null` 清除。生成的 `SetSchedule(...)` 无法等待提交，请勿直接写底层数据。 |
| 临时覆盖或停止 | `node.SetActiveSchedule(rule)` 或 `node.SetActiveSchedule(null)`，保留原偏好。重新挂树时有偏好就优先恢复，否则沿用该对象的内存规则。 |
| 暂停或恢复 | 传入 `rule with { Enabled = false }` 暂停，恢复时将 `Enabled` 改为 `true`。同一次挂树内，只改开关、超时或补执行窗口会保留原起点。 |
| 内存重新计时 | `node.RestartActiveSchedule(rule)` 只接受启用的延迟或固定间隔，即使值相同也重新起算。适合每次输入后重新倒计时。 |
| 应用并重新计时 | `await node.RestartIntervalAsync(rule, token)` 只接受启用的固定间隔，保存方式遵循 `Persistence`。 |

例如，10:00 开始每隔 25 分钟提醒。10:07 普通保存同一间隔，下一次仍是 10:25。
此时调用 `RestartIntervalAsync`，下一次改为 10:32。EAV 只保存配置，计时进度和最近结果随摘树失效。
若希望最后一次输入 30 秒后只执行一次，每次输入时调用
`node.RestartActiveSchedule(new ScheduleInfo { Trigger = new DelayTrigger(TimeSpan.FromSeconds(30)) });`。

## 查询、预览和取消

通过[插件 DI](host-services.md) 注入 `IScheduleService schedules`。传入当前挂树的节点实例。
`GetAttachedNodes()` 包括隐藏和不可搜索的定时节点，插件卸载后不要保留节点引用。

- `var state = await schedules.GetStateAsync(node, token);` 返回 `ScheduleState`。
  `Schedule` 与 `SavedSchedule` 分别表示生效值和偏好。仅允许持久化且两者不同时
  `IsTemporary` 为真。判断是否支持持久化看 `Options`。
- `schedules.Preview(rule)` 按新规则计算。编辑已有节点时先读取状态，再用
  `schedules.Preview(rule, node)` 保留相同触发器的进度。预览和 `NextRunAt` 返回可空 UTC 时间。
  时区无效、Cron 语法错误或日期永远无法匹配时，预览和保存都会失败。
- `Changed` 可能在任意线程触发。按需重读状态，更新界面时切回 UI 线程，停止时退订。
  编辑规则、重新计时、重新挂树或已知采集需求变化时，`Revision` 会更新，可据此识别过期草稿。
  `LastResult` 和 `Error` 用于排查本次挂树期间的问题。
- `if (state.RunId is { } id) schedules.CancelRun(id);` 只请求取消本轮，保留下次计划。
  用 `IsCancelling` 判断取消是否正在进行。暂停、清除、更换规则或重新计时都不会强停已开始的回调。

## 执行、超时与补执行

`ScheduledNodeContext` 提供本轮 `RunId`、原定时刻 `ScheduledAt`、实际开始时刻
`StartedAt`（均为 UTC）和可空的 `Snapshot`。宿主已把采集和回调登记为同一个
[托管任务](managed-tasks.md)。返回覆盖全部工作和清理的 `Task`，把 token 传给下游。
同一节点在回调和取消清理结束前会跳过重叠节拍。摘树或停止插件会撤销定时并请求取消。

- 可选的 `Timeout` 必须大于零且不超过 4,294,967,294 毫秒。到期请求协作取消。
- 计时器晚到 5 秒以内正常执行。超过 5 秒默认跳过。设置正数 `CatchUpWindow` 后，
  只补本次挂树期间仍在窗口内的最近一次错过的触发。重启或重新挂树不补之前的轮次。

## 按需采集桌面上下文

默认不采集，`Snapshot` 为 `null`。需要上下文时在节点上声明资源。此例要求前台资源管理器
中有选中项，前台应用信息可选。

```csharp
public ScheduledContextRequirements GetScheduledContextRequirements() =>
    new(Required: CaptureResources.ExplorerSelection,
        Optional: CaptureResources.WindowIdentity);
```

宿主展示状态和每轮执行前都可能查询声明，方法应快速返回且无副作用。
`RequirementsKnown` 为假表示需求尚未确认。显示规则和资源可用
`ScheduleDisplay.Describe(state.Schedule)` 和 `ScheduleDisplay.Resources(state.Requirements.Required)`。

宿主在发现到期时确定前台窗口，独立采集[调用快照](invocation-snapshot.md)。
其他窗口的选中项无法满足 `ExplorerSelection`。声明 `SelectedText` 可能触发模拟 Ctrl+C 取词。
必需资源缺失、为空或采集超时会跳过本轮。可选资源失败仍可执行，检查
`context.Snapshot?.CaptureReport` 和实际数据。采集请求有 5 秒超时，并与回调共享本轮
`Timeout`。只声明业务必需的资源，避免把窗口标题、选中文本或剪贴板内容写进日志。

## 游戏模式下的定时任务

[游戏模式](host-services.md#游戏模式状态和通知)生效时，定时任务仍按规则触发。宿主会跳过
`CaptureResources.SelectedText` 取词。将它列为 `Required` 会跳过本轮，列为 `Optional`
时回调可以在没有选中文本的情况下继续。

如果提醒应在游戏期间静默，在 `OnScheduledAsync` 中显示通知前检查
`MioAppContext.Current.IsGameModeActive`。如果还要避免采集，在
`GetScheduledContextRequirements()` 中也检查该状态并返回 `default`，因为采集发生在回调之前。
