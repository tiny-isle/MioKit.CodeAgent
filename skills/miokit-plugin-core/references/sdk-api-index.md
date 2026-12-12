# 常用公开 API 索引

这是插件开发最常用的**公开 NuGet API**入口。所有 Sdk 类型默认使用 `using MioKit.Sdk;`；Avalonia 控件位于 `MioKit.Sdk.Controls`，插件窗口扩展位于 `MioKit.Extensions.Extensions`，WebView2 类型位于 `MioKit.Webview2`。此索引用于定位主题，不替代每个主题中的约束和示例。

| 目标 | 首选类型 / 成员 | 继续阅读 |
|---|---|---|
| 插件入口、生命周期与卸载清理声明 | `PluginBase`、`IPlugin`、`IPluginContext`、`[PluginAccess]`、`IPluginDataCleanupProvider`、`PluginDataCleanupPlan`、`RegisterBase<T>`、`MioIoc`、`IPluginLifecycleComponent` | [plugin-core.md](plugin-core.md) |
| 插件 Context 通用服务解析 | `IPluginServiceContext.Services`（`IComponentContext`）、`GetRequiredService<T>`、`TryGetService<T>` | [host-services.md](host-services.md)、[plugin-core.md](plugin-core.md) |
| 跨插件方法调用 | `IPluginCallClient`、`IPluginCallStrategy`、`PluginCallRequest`、`PluginCallResponse`、`PluginCallErrorCodes` | [plugin-calls.md](plugin-calls.md) |
| 节点、树、持久化 | `MioObject`、`RootNode`、`IMioDataProvider`、`MioObjectExtensions`、`EavQuery` | [nodes-and-tree.md](nodes-and-tree.md) |
| 节点面板与拖放 | `NodePaletteAttribute`、`NodePalette`、`MioDragProtocol`、`MioDragPayload`、`MioNodeDragDrop`（`MioKit.Extensions.Helpers`） | [node-drag-drop.md](node-drag-drop.md) |
| 节点能力组合 | `IFeature`、`IInvokeFeature`、`IInvocationPresentationFeature`、`IRequireTargetWindowFeature`、`ISearchableFeature`、`IAliasNameFeature`、`IPinnedFeature`、`IUseFeature` | [features.md](features.md) |
| EAV / 内存属性 | `EavProperty<T>`、`SettingEavProperty<T>`、`MemoryProperty<T>`、`EavPropertyBuilder<T>`、`SettingEavPropertyBuilder<T>`、`MemoryPropertyBuilder<T>`、`MemoryPropertyBuilder<T>.WithId`、`MioObject.ReadPropertyAsync<T>`、`[EavRelation]`、`[MemoryRelation]`、`SettingEditorKind` | [extension-properties.md](extension-properties.md) |
| 搜索与匹配 | `SearchRequest`、`SearchResult`、`IWriteOnlyResultList<T>`、`SearchHelper.TryMatch`、`ITextMatcher` | [search.md](search.md) |
| 作用域/命令式搜索 | `IAttachPanelFeature`、`IAttachPanelSearchFeature`、`ISearchScopeFeature`、`SearchScopeFeatureBase` | [attach-search-panel.md](attach-search-panel.md) |
| 执行环境 | `InvokeContext`、`InvokeContext.CancellationToken`、`InvocationSnapshot`、`IInvocationSnapshotProvider`、`IInvocationCaptureService` | [invocation-snapshot.md](invocation-snapshot.md) |
| 入口交互声明 | `IInvocationPresentationFeature`、`IInvocationPresentationProvider`、`InvocationPresentation`、`InvocationPresentationRequest`、`InvocationInteraction` | [invocation-presentation.md](invocation-presentation.md) |
| 前台变更、全屏状态与启动器目标 | `IForegroundWindowMonitor`、`ForegroundWindowChangedEventArgs`、`MioAppContext.Current.IsExternalForegroundFullscreen`、`IRequireTargetWindowFeature` | [invocation-snapshot.md](invocation-snapshot.md)、[features-basics.md](features-basics.md)、[host-services.md](host-services.md) |
| 结果附加操作 | `IResultActionProviderFeature`、`ISearchResultAction`、`SearchResultActionBase`、`IResultActionExtensionRegistry`、`IResultActionExtensionHandler`、`ResultActionExtensionContext`、`ClipboardContextNodeTypes` | [result-action.md](result-action.md) |
| 模态对话框 / 节点选择 | `MioDialogPanel`、`MioDialogWindow`、`MioNodeList`、`MioNodeSearch` | `miokit-plugin-avalonia-ui` 的 [对话框与节点列表](../../miokit-plugin-avalonia-ui/references/dialogs-and-node-list.md) |
| 搜索框内编辑 UI | `ISearchBoxWindow`、`IDialogContext`、`DialogResult` | `miokit-plugin-avalonia-ui` |
| 热键与输入 Hook | `IHotkeyFeature`、`IGlobalHotKeyService`、`IKeyboardHook`、`IMouseHook`、`IKeyboardInputHandler`、`IMouseInputHandler`、`MouseEventArgs.ExtraInfo`、`IInputHookDispatcher`（可选） | [input-hooks.md](input-hooks.md) |
| 游戏模式状态和通知 | `MioAppContext.Current.IsGameModeActive`、`MioAppContext.Current.GameModeVersion`、`GameModeChangedEventMessage` | [input-hooks.md](input-hooks.md)、[host-services.md](host-services.md) |
| 节点定时任务 | `ISchedulerFeature`、`SchedulerOptions`、`ScheduleInfo`、`ScheduleTrigger`、`ScheduledNodeContext`、`ScheduledContextRequirements` | [scheduled-tasks.md](scheduled-tasks.md) |
| 定时配置、预览与取消 | `SchedulerExtension`、`IScheduleService`、`ScheduleState`、`ScheduleDisplay`、`ScheduleAction.Instance`（MioKit.Extensions） | [scheduled-tasks.md](scheduled-tasks.md#查询预览和取消)、[result-action.md](result-action.md) |
| 插件托管任务 | `IMioTaskService`、`MioTaskOptions`、`MioTaskSnapshot`、`MioTaskCancellationReason`；构造注入或通用 Context 解析，任务专用扩展仍可用 | [managed-tasks.md](managed-tasks.md) |
| 宿主通知 | `IToastService`、`ToastOptions`、`ToastLevel`、`ToastProgress`、`ToastAction` | [toast.md](toast.md) |
| 图标、文件和窗口 | 插件 DI 的 `IPluginIconService`、`IconRequest`、`IIconLease`、`IconLease`、`IIconProviderFeature`、`IconSource`、`ShellHelper`、`WindowManager`、`PluginWindowExtensions.SetPluginIcon` | [sdk-helpers.md](sdk-helpers.md)；Avalonia 控件见 `miokit-plugin-avalonia-ui` |
| Lua 脚本与插件对象 | `ILuaScriptService`、`LuaScriptMethodDefinition`、`LuaObjectScope`、`LuaExecutionOptions` | [lua-scripting.md](lua-scripting.md) |
| Host MCP 插件工具 | `IMcpToolContributor`、`IMcpToolRegistry`、`McpModuleDefinition`、`McpMethodDefinition`、`McpMethodAccess` | [host-mcp.md](host-mcp.md) |
| 宿主服务和事件 | `IMioEventBus`、`IForegroundWindowMonitor`、`ForegroundWindowChangedEventArgs`、`IImageService`、`IFocusRequestService`、`ILocalWebhostClient` | [host-services.md](host-services.md) |
| WebView2 + Vue + 共享 JS runtime | `MioWebview2`、`[JsService]`、`ServiceBridge`、`MioAppContext.Current.Environment.JavaScriptRuntimeDirectory` | `miokit-plugin-webview2` |
| 打包与依赖 | `plugin.json`、MSBuild `Pack` 项、MCP `pack_plugin` / `inspect_plugin_nupkg`（不 push） | [packaging.md](packaging.md)、[nuget.md](nuget.md) |

## 新增能力版本

只记录能力的引入版本，不在这里维护最新包版本或模板依赖快照。最新发布版本查
[NuGet 依赖参考](nuget.md#新增能力与包版本查询)中的包页面。

| 引入版本 | 新增能力 |
|---|---|
| SDK 1.2.2 | [启动器目标窗口标记](features-basics.md) |
| SDK / Extensions 1.2.3（按功能） | [托管任务](managed-tasks.md)、[节点拖放](node-drag-drop.md)、[前台窗口变更](invocation-snapshot.md)、[Hook 分发与 ExtraInfo](input-hooks.md) |
| SDK 1.3.0 | [Toast 通知](toast.md)、[外部前台全屏状态](invocation-snapshot.md) |
| MioKit.Sdk 1.3.3 | [游戏模式状态和通知](host-services.md#游戏模式状态和通知)、[节点定时任务](scheduled-tasks.md)（搜索菜单另需 Extensions 提供 `ScheduleAction`） |
| MioKit 1.3 系列，最低补丁版本待公开资料确认 | [Lua 脚本](lua-scripting.md)、[桌面 Host MCP](host-mcp.md)、[通用 Context 服务解析和图标 DI](host-services.md) |

版本系列不代表每个补丁版本都支持。编译前核对已还原的公开 SDK 中的类型和成员；
涉及宿主实现或 MCP 调用时，再确认目标宿主实际提供服务或公布对应 Schema。

## 使用规则

1. 先按表定位主题；只读当前功能需要的文档。
2. 文档未列出的类型或成员，不要根据名称猜测。先在已安装 NuGet 包的 IDE metadata/XML documentation 中确认，再使用。
3. 遇到跨主题场景（例如可搜索节点 + EAV + 热键），分别遵守各主题的生命周期、预加载与线程约束。
4. 不要按 NuGet 包内磁盘路径推断命名空间：绝大多数 API 都在 `MioKit.Sdk` 根命名空间。
