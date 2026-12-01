# Feature：节点与基础行为

本文涵盖节点与基础行为。需要结果操作、附着搜索框、插件或窗口 Feature → [features-search-and-ui.md](features-search-and-ui.md)；生成 Get/Set、内置 EAV → [extension-properties.md](extension-properties.md)。

**图例：** 标记 = 仅声明接口；行为 = 须实现方法。存储：EAV / Memory / 无。

**目录约定：** Sdk 将 Feature 接口与 `partial` 扩展类**成对放在** `Features/`。插件同样在 `plugin/Features/` 成对定义。

---

## 选用宿主内置 Feature

先按节点需要的入口选择接口，再查接口相邻的 `*.Extensions.cs`。不要重新定义宿主已有属性或复制其 GUID。接口使宿主识别能力，扩展属性保存数据，行为接口还要实现回调，三者不能互相替代。持久化节点如果会被宿主同步读取，构造时把相应 EAV 属性追加到 `PreloadPropertySource`；冷加载路径若改用批量预取，也必须在同步消费者第一次读之前完成。不要把 MemoryProperty 塞入 EAV 预加载表。

| 能力 | 选用与核对 |
|---|---|
| 可执行节点 | `IInvokeFeature`，实际等待业务完成并传播失败/取消。它本身不代表需要最近使用统计。 |
| 最近使用 | `IUseFeature`，预加载 `RecentExtension.UseCountProperty` 与 `RecentExtension.LastUseTimeProperty`；按下文确定计数方。 |
| 别名搜索 | `IAliasNameFeature` + `AliasNameExtension.AliasNameProperty`；为同步匹配预取别名。 |
| 全局快捷键入口 | `IHotkeyFeature` + `HotkeyExtension.HotkeyProperty`；验证已保存快捷键在重挂树后可读，并能走正常执行入口。 |
| 固定或排序 | `IPinnedFeature` + `PinnedExtension.IsPinnedProperty` / `PinnedExtension.PinnedOrderProperty`；两项一起预加载再进行筛选、排序。 |
| 搜索排除 | `IIgnoreSearchFeature` + `IgnoreSearchExtension.IgnoreSearchProperty`；自定义搜索遍历也要按该属性排除，不假设所有查询都会替你过滤。 |
| 图标 | `IIconProviderFeature` 还需实现 `GetIconAsync`；如果同步依赖已存的图标 ID，预取 `IconExtensions.CachedIconIdProperty`。不要预加载非持久化的 `IconRevisionProperty`。 |

主源码中，`LaunchItemNodeBase` 展示了上述多个能力同在一个节点上的构造约定；`LuaScriptNode` 展示了使用其中一部分。不要为只需某一个能力的节点照抄整个组合。

---


## IFeature（根接口）

```csharp
public interface IFeature
{
    MioObject CoreObject { get; }
    string? Name { get; set; }
    string? Description { get; set; }
}
```

所有 `MioObject` 均实现 `IFeature`（`CoreObject` 返回自身）。`FeatureRegistry` **不**将 `IFeature` 自身作为可检索 Feature 注册。

树遍历、`HasFeature` / `GetFeature`、RootNode 检索 → **[nodes-and-tree.md](nodes-and-tree.md)** §3–§5。扩展属性 Get/Set、变更通知 → **[extension-properties.md](extension-properties.md)**。

### Name / Description（接口成员 + EAV 持久化）

| 层 | 说明 |
|----|------|
| **接口** | `IFeature.Name` / `Description` 为根接口成员，凡实现 `IFeature` 的类型均可读写 |
| **EAV 定义** | `MioFeatureExtensions.NameProperty` / `DescriptionProperty`（`[EavRelation(typeof(IFeature))]`） |
| **`MioObject` 实现** | CLR 属性 `get => this.GetName()` / `set => this.SetName(value)`，赋值触发 `INotifyPropertyChanged` |
| **MVVM** | **`MioObject` 可直接作 Avalonia 绑定源**（`DataContext = node`，绑定 `Name` / `Description`），无需额外 ViewModel 包装 |

```csharp
// 构造 / 代码赋值
node.Name = "标题";
node.Description = "说明";

// AXAML 绑定（preview 或插件内 Avalonia 视图）
// <TextBox Text="{Binding Name}" />
// <TextBlock Text="{Binding Description}" />

// 异步读库（持久化节点、尚未 BatchLoad 时）
await node.GetNameAsync();
```

自定义 Feature 接口继承 `IFeature` 即自动拥有 `Name` / `Description` 成员；勿在子接口重复声明。

---

## IRootNodeFeature

| 项 | 说明 |
|----|------|
| 类型 | 标记 |
| 实现者 | `RootNode`（全局单例根） |
| 功能 | 标识根节点 |

插件节点一般**不**实现此接口。

---

## IMemoryNodeFeature

| 项 | 说明 |
|----|------|
| 类型 | 标记 |
| 扩展类 | 无 |
| 持久化 | EAV 与父子关系默认不写库；EAV 可用 `ForcePersistence` 显式例外 |

实现此接口的 `MioObject` 表示**内存节点**：进程内可正常挂树、读写 EAV、参与搜索与 `InvokeAsync`，但宿主 **不会** 将以下内容落库：

| 操作 | 持久化节点 | 内存节点（`IMemoryNodeFeature`） |
|------|------------|----------------------------------|
| `StoreAsync` | ✅ 写入 `MioObjects` | ❌ 跳过 |
| `SetXxx()` / EAV 变更 | ✅ 批量写 `MioPropertyValues` | 默认跳过；属性 `.WithForcePersistence()` 时异步写入 |
| `SetParent(...)` | ✅ 更新 `MioObjects.ParentId` | ❌ 跳过 |
| 进程重启后 | 从数据库恢复 | 默认丢失；强制属性加入 `PreloadPropertySource` 后可恢复 |

适用：会话级临时节点、运行时动态组装的树、无需跨重启保留的配置。

```csharp
using MioKit.Sdk;

[EavType(MyPluginConst.TempNodeTypeId)]
public class TempRuntimeNode : MioObject, IMemoryNodeFeature, IInvokeFeature
{
    public TempRuntimeNode(string id) : base(id) { }
    public override Guid MioType => MyPluginConst.TempNodeType;

    public Task InvokeAsync(InvokeContext ctx) => Task.CompletedTask;
}

// 仅内存：挂树有效，但不会写 ParentId / EAV
var node = new TempRuntimeNode(Guid.NewGuid().ToString());
node.SetName("临时项");           // 仅内存
node.SetParent(group);            // 仅内存，不写 MioObjects.ParentId
```

### 与单属性 Memory 的区别

| 机制 | 粒度 | 说明 |
|------|------|------|
| **MemoryProperty** | 单属性 | `[MemoryRelation]`，见 [extension-properties.md](extension-properties.md) |
| **IMemoryNodeFeature** | **整节点** | 主表与父子关系不刷盘；EAV 默认不刷盘，`ForcePersistence` 可例外 |

内存节点仍可 `GetXxx` / `SetXxx`；Runtime 跳过 `StoreAsync`，仅让标记 `ForcePersistence` 的 EAV 进入原有异步批处理。自定义强制属性必须加入 `PreloadPropertySource`，且插件内存节点需处在插件根子树中才能在“卸载并删除数据”时自动清理。

---

## IAliasNameFeature

| 项 | 说明 |
|----|------|
| 类型 | 标记 |
| 扩展类 | `AliasNameExtension` |
| 属性 | `AliasName` — `EavProperty<List<string>>`，经 `AliasNameConvert` 序列化 |
| 搜索匹配 | 对节点调用 `IFeature.TryMatch`，`SearchHelper` 内部读取 `GetAliasName()` 与 `Name` 一并匹配 |

```csharp
feature.SetAliasName(new List<string> { "别名1" });
// 搜索前 BatchLoad AliasNameProperty，循环内：
if (node.TryMatch(request.SearchText!, out var match, out var title)) { ... }
```

→ 详见 [search.md](search.md) §6

---

## IHotkeyFeature

| 项 | 说明 |
|----|------|
| 类型 | 标记，**继承 `IInvokeFeature`** |
| 扩展类 | `HotkeyExtension` |
| 属性 | `Hotkey` — `EavProperty<HotKeyInfo>` |

热键触发时走 `InvokeAsync`，上下文为 `InvokeContext.FromHotKey`，其中 `Context` 为 `IInvocationSnapshotProvider.GetContextAsync()` 返回的 `InvocationSnapshot`（见 [invocation-snapshot.md](invocation-snapshot.md)）。节点 **挂树** 后由宿主节点热键桥接服务自动向 `IGlobalHotKeyService` 注册（Id = 节点 Id）。

**Hook / 匹配 / 自定义 Handler 细节** → [input-hooks.md](input-hooks.md)

---

## IIgnoreSearchFeature

| 项 | 说明 |
|----|------|
| 类型 | 标记 |
| 扩展类 | `IgnoreSearchExtension` |
| 属性 | `IgnoreSearch` — `EavProperty<bool>` |

---

## ISearchableFeature

| 项 | 说明 |
|----|------|
| 类型 | **行为** |
| 方法 | `ValueTask SearchAsync(SearchRequest, IWriteOnlyResultList<SearchResult>, CancellationToken)` |
| 检索 | `RootNode.Root.GetFeatureInstances<ISearchableFeature>()` |

完整搜索约定、`SearchRequest`/`SearchResult` 字段、匹配与排序 → [search.md](search.md)

在 `SearchAsync` 中匹配 `request.SearchText` 并 `results.Add(new SearchResult(request, node) { Title = ... })`。`OwnerObject` 须为可执行节点，非搜索组。

---

## IInvokeFeature

| 项 | 说明 |
|----|------|
| 类型 | **行为** |
| 方法 | `Task InvokeAsync(InvokeContext context)` |

用户选中并执行（回车/运行）时调用。`InvokeContext` 携带 `InvocationSnapshot`（环境快照）、来源与可选 `SearchResult` → [invocation-snapshot.md](invocation-snapshot.md)。

需要声明执行前收起入口或继续面板交互时，组合实现 `IInvocationPresentationFeature` →
[invocation-presentation.md](invocation-presentation.md)。需要把执行登记为可查询、可取消且随插件停止排空的任务时，使用
[managed-tasks.md](managed-tasks.md) 的插件绑定 `IMioTaskService`；入口签名不变，
宿主不会自动托管所有节点调用。节点面板分类使用
[node-drag-drop.md](node-drag-drop.md) 的显式标记。

---

## IInvocationPresentationFeature

| 项 | 说明 |
|----|------|
| 类型 | **组合行为**（可选），继承 `IFeature` 与 `IInvocationPresentationProvider` |
| 方法 | `InvocationPresentation GetPresentation(InvocationPresentationRequest request)` |

与 `IInvokeFeature` 组合。同步、无副作用地声明入口交互意图；宿主负责窗口与焦点，
节点不得自行隐藏搜索窗。未实现时按 `Default`（入口原规则）。

```csharp
public class LaunchAppNode : MioObject, IInvokeFeature, IInvocationPresentationFeature
{
    public LaunchAppNode(string id) : base(id) { }

    public InvocationPresentation GetPresentation(InvocationPresentationRequest request) => new()
    {
        Interaction = InvocationInteraction.CompleteBeforeExecution
    };

    public Task InvokeAsync(InvokeContext context) => Task.CompletedTask;
}
```

完整约定（`Continue` / `CompleteBeforeExecution`、结果动作 Provider、组合转发）见
[invocation-presentation.md](invocation-presentation.md)。

---

## IRequireTargetWindowFeature

| 项 | 说明 |
|----|------|
| 类型 | 标记，继承 `IInvokeFeature`，无额外成员、无 EAV |
| 消费方 | 启动器和主面板；搜索框和全局热键执行规则不变 |
| 判断对象 | 启动器代理入口看实际目标节点是否实现该接口 |

节点通过启动器或主面板执行时，宿主必须先切换到捕获的目标窗口，并在进入 `InvokeAsync` 前确认窗口仍是该目标。目标不存在、已关闭、身份变化或激活失败时，宿主提示失败，不调用 `InvokeAsync`。

未实现该接口的节点（含旧插件）仍会尝试切换到有效目标；没有目标或切换失败时继续执行。此时调用快照的 `ForegroundWindow.Handle` 为空，剪贴板仍按宿主现有规则采集，插件须容忍缺少窗口上下文。旧插件无需重新编译。依赖输入注入、选中内容或特定外部窗口的节点，在更新 SDK 后实现此标记；普通应用、文件夹和系统入口不要实现。

```csharp
public class PasteIntoTargetNode : MioObject, IRequireTargetWindowFeature
{
    public PasteIntoTargetNode(string id) : base(id) { }
    public override Guid MioType => MyPluginConst.PasteNodeType;

    public Task InvokeAsync(InvokeContext context)
    {
        // 启动器进入这里时，目标窗口已经在前台。
        return Task.CompletedTask;
    }
}
```

快照字段见 [invocation-snapshot.md](invocation-snapshot.md)。持续监听前台变化用 `IForegroundWindowMonitor`，见 [host-services.md](host-services.md)。

---

## IPinnedFeature

| 项 | 说明 |
|----|------|
| 类型 | 标记，继承 `IInvokeFeature` |
| 扩展类 | `PinnedExtension` |
| 属性 | `IsPinned` (`bool?`)、`PinnedOrder` (`int?`，越小越靠前) |

---

## IUseFeature

`IUseFeature` 继承 `IInvokeFeature`。可执行节点如果需要出现在「最近使用」中，或让搜索按使用频率排序，必须同时落实 **声明接口、预加载、成功后计数**。仅声明接口不会自动预加载属性，也不保证所有执行入口都会计数。

| SDK 属性 | 类型 | 用途 |
|---|---|---|
| `RecentExtension.UseCountProperty` | `int?` | 使用次数，缺失值按 0 处理 |
| `RecentExtension.LastUseTimeProperty` | `DateTime?` | 最近使用时间 |

在持久化节点的构造函数中追加两项，保留基类已配置的属性。搜索和最近使用列表会同步调用 `GetUseCount()` / `GetLastUseTime()`，不能只靠首次执行时的异步读取。

```csharp
public MyNode(string id) : base(id)
{
    PreloadPropertySource =
    [
        ..PreloadPropertySource,
        RecentExtension.UseCountProperty,
        RecentExtension.LastUseTimeProperty
    ];
}
```

对**由节点自己负责统计**的入口，将下列语句放在实际业务确认成功之后，并保证各入口汇合到同一统计点：

```csharp
await this.IncreaseAsync().ConfigureAwait(false);
```

`IncreaseAsync` 会读取旧次数、加一，并更新最后使用时间。不要在异常、取消、验证失败、空操作分支或 `finally` 中调用；不要再单独更新同一次执行的时间，不要 fire-and-forget。不保证并发读改写原子性，同一节点需要精确并发计数时应在拥有统计责任的服务层串行化。

**先确认谁负责计数。** MioKit 源码 `f71bd1a` 中，FlashStart 的 `LaunchItemNodeBase`（及独立处理的 `ChainLaunchNode`）和保存的 `LuaScriptNode` 在自身业务成功后计数；搜索入口显式跳过这些类型，避免重复。普通插件节点不享有该类型豁免；当前搜索入口在部分路径（例如最近使用和部分固定入口）会在成功返回后调用 `IncreaseAsync`，另有只更新时间的路径。不能假设所有入口都统计，也不能对普通插件节点无条件叠加自计数。逐个核对目标宿主版本的入口，保证同一次成功只有一个所有者；若要求入口全覆盖且宿主无相应扩展点，先协调宿主统计契约，不要通过猜来源、延时或重复写入兜底。

**验收**：先重启或重新挂树验证已存使用数据在首次搜索就可读；分别验证搜索、最近使用、固定入口和实际支持的其他入口；每次成功 +1，失败或取消不增加，绝不 +2。参考主源码 `MioKit.Sdk/Features/IUseFeature.Extensions.cs`、`MioKit.FlashStart/Nodes/LaunchItemNodeBase.cs`、`MioKit.Framework/Services/SearchInvocationService.cs` 和 `MioKit.Framework/Services/Scripting/LuaScriptNodeService.cs`。

----|------|
| 类型 | 标记，继承 `IInvokeFeature` |
| 扩展类 | `RecentExtension` |
| 属性 | `LastUseTime` (`DateTime?`)、`UseCount` (`int`) |
| 便捷 | `await feature.IncreaseAsync()` — 次数 +1，更新 `LastUseTime` |

---

## IIconProviderFeature

| 项 | 说明 |
|----|------|
| 类型 | **行为** + EAV + 非持久化 revision |
| 扩展类 | `IconExtensions` |
| EAV | `CachedIconId` — host `IIconService` 中的稳定图标 ID |
| Memory | `IconRevision` — 图标来源变化通知，不保存解码图片 |
| 方法 | `ValueTask<IIconLease?> GetIconAsync(IconRequest, CancellationToken)` |

```csharp
public ValueTask<IIconLease?> GetIconAsync(
    IconRequest request,
    CancellationToken cancellationToken)
{
    // 插件长期持有的共享图片：每次调用仍返回一个新的无所有权 lease。
    if (_sharedImage is not null)
        return ValueTask.FromResult<IIconLease?>(IconLease.Borrowed(_sharedImage));

    // 冷图标交给宿主从磁盘打开；最后一个 lease 释放后 Bitmap 可被回收。
    return _iconService.OpenFileAsync(_cachedFilePath, request, cancellationToken);
}

// 图标文件、鉴权状态或生成参数变化后通知可见控件重新请求。
this.InvalidateIcon();
```

`Owned` 用于本次调用新建且应随控件释放的图片，引用计数资源使用
`IconLease.Create(image, release)`。Provider 由宿主在后台调度，不能依赖 UI 线程；
返回 `null`、抛出异常或加载失败时，UI 会继续尝试祖先 Provider 并最终显示 MioKit 默认图标。
图标缓存、在线来源与 lease 规则 → [sdk-helpers.md](sdk-helpers.md)。

---

