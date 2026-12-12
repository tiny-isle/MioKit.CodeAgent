---
name: miokit-plugin-core
description: >-
  MioKit 已有插件项目的核心开发规范。用于插件入口、DI、生命周期、MioObject 节点、Feature、EAV、搜索、节点拖放、定时任务、Cron、托管任务、Toast 通知、Lua 脚本、Host MCP、宿主服务、游戏模式、输入 Hook、依赖和打包；当工作区已有 plugin/plugin.json 或插件 Register 类时使用；编写、保存宿主 Lua 脚本或调用、提供桌面 Host MCP 工具也使用本 Skill，不要求现有插件工程。新建解决方案使用 miokit-plugin-new；Avalonia AXAML 使用 miokit-plugin-avalonia-ui；MioWebview2、JsService 或 Vue 使用 miokit-plugin-webview2。
---

# MioKit 插件核心开发

本 Skill 负责已有 MioKit 插件项目的非 UI 能力。参考文档同时包含 API 约定和使用规范，
它们是实现插件时的规范依据；新增 API 的引入版本见
[sdk-api-index.md](references/sdk-api-index.md)。确认当前依赖与宿主支持后再使用新增能力。

**上下文边界：** 先从主题索引打开与当前改动直接对应的一篇文档。只有它明确链接的能力
也是当前任务的一部分时，才继续打开下一篇；不要预读节点、Feature、搜索或 EAV 文档。
一个主题的“路由”页只用于选择其下的一篇细分文档，不替代细分文档本身。

## 路由

- 任务是开发插件，且没有 `plugin/plugin.json`、插件 `*Register.cs` 或已有解决方案时，停止并使用
  `miokit-plugin-new`；不要手写插件骨架。
- 编写或管理宿主 Lua 脚本、注册 Lua 对象、从插件运行 Lua：读 [lua-scripting.md](references/lua-scripting.md)。连接、调用或向宿主贡献 MCP 工具：读 [host-mcp.md](references/host-mcp.md)。仅编写宿主脚本无需创建插件项目。
- 出现 `.axaml`、`Ti.Avalonia.Shadcn`、Avalonia 控件、Dialog 或 Preview 时，和本
  Skill 一起使用 `miokit-plugin-avalonia-ui`。
- 出现 `MioWebview2`、`MioKit.Webview2`、`[JsService]`、Vue、`vue-ui`、`ui/dist`
  或 `pnpm` 时，和本 Skill 一起使用 `miokit-plugin-webview2`。
- 搜索、节点、Feature、服务和插件生命周期始终归本 Skill；不要为这些能力另造 UI
  层实现。

**查证边界：** 文档记录能力的引入版本，最新包版本查 NuGet。以公开 SDK 仓库、NuGet 包及公开文档核对 API，宿主调用以实际发现的 Schema 为准；不把私有实现当作插件契约，也不引用私有提交号、路径或类型。

## SDK 命名空间约定

绝大多数 SDK 类型位于 `MioKit.Sdk`，插件代码通常统一使用：

```csharp
using MioKit.Sdk;
```

不要根据磁盘目录臆造命名空间。`MioKit.Sdk.Controls` 只包含少数 Avalonia 控件；
`MioWebview2` 位于 `MioKit.Webview2`，`[JsService]` / `ServiceBridge` 位于
`MioKit.Webview2.Core`，详见 WebView2 Skill。

## 阅读流程

1. 对插件开发任务，确认工作区已经由 `miokit-plugin-new` 创建，并按需建立 `Features`、`Models`、
   `Nodes`、`Services` 和 `Views` 目录；不要添加空占位文件。
2. 按主题索引选择**一项**与当前改动直接相关的参考并实现。入口或生命周期改动才读
   `plugin-core.md`；跨插件方法调用读 `plugin-calls.md`；新增节点才读
   `nodes-and-tree.md`；搜索改动才读 `search.md`。
3. 文档涉及某一 Feature、属性或搜索框附着时，先打开该主题的路由页，再只选一个细分
   文档。不要因为创建节点就预读全部 Feature、搜索和 EAV 规则。
4. 交付前仅按改动范围补读检查项；打包时使用 MCP 工具校验 `plugin.json`、生成所需
   Guid、打包并检查 nupkg。工具入口和参数以当前 MCP schema 为准，不自行执行仓库脚本
   或 `dotnet pack`。

## 主题索引

| 主题 | 参考文档 |
|---|---|
| 插件入口、DI、生命周期 | [plugin-core.md](references/plugin-core.md) |
| `plugin.json` | [plugin-json.md](references/plugin-json.md) |
| 节点、挂树、数据访问 | [nodes-and-tree.md](references/nodes-and-tree.md) |
| 节点面板分类与拖放协议 | [node-drag-drop.md](references/node-drag-drop.md) |
| Feature 选型与组合 | [features.md](references/features.md) |
| EAV、Setting、Memory（先选定义或高级） | [extension-properties.md](references/extension-properties.md) |
| 搜索 | [search.md](references/search.md) |
| 附着到搜索框（先选基础或 command） | [attach-search-panel.md](references/attach-search-panel.md) |
| 结果菜单 | [result-action.md](references/result-action.md) |
| 调用快照 | [invocation-snapshot.md](references/invocation-snapshot.md) |
| 入口交互声明 | [invocation-presentation.md](references/invocation-presentation.md) |
| 跨插件方法调用 | [plugin-calls.md](references/plugin-calls.md) |
| Lua 宿主脚本、插件 Lua 对象和运行 | [lua-scripting.md](references/lua-scripting.md) |
| 桌面 Host MCP 与工具贡献者 | [host-mcp.md](references/host-mcp.md) |
| 宿主服务、事件和游戏模式状态通知 | [host-services.md](references/host-services.md) |
| 节点定时任务、延迟、固定间隔、Cron 与到点采集 | [scheduled-tasks.md](references/scheduled-tasks.md) |
| 托管任务、查询与协作取消 | [managed-tasks.md](references/managed-tasks.md) |
| 宿主 Toast 通知、进度与操作 | [toast.md](references/toast.md) |
| 输入 Hook、热键和游戏模式下的 Hook 启停 | [input-hooks.md](references/input-hooks.md) |
| SDK 辅助 API 和反模式 | [sdk-helpers.md](references/sdk-helpers.md) |
| NuGet 与加载边界 | [nuget.md](references/nuget.md) |
| 打包、验包和发布 | [packaging.md](references/packaging.md) |
| 常用公开 API 索引 | [sdk-api-index.md](references/sdk-api-index.md) |

## 核心检查

- [ ] `RegisterBase<T>` 在程序集内唯一；入口使用 `PluginBase` 和
  `Keyed<IPlugin>(PluginId)`，构造函数不解析容器。
- [ ] 使用 `[PluginAccess]` 时，目标类及其外层类满足 `partial` 约束；特性参数指向
  具体的 `IRegister` / `IPlugin` 实现，且具体插件类型已注册到插件 IOC。
- [ ] 随插件启停的后台服务通过 `IPluginLifecycleComponent` 注册，不塞进
  `StartCoreAsync` 或 `StopCoreAsync`。
- [ ] 插件代码统一从插件 DI 获取服务，优先构造注入；插件 Scope 继承宿主全局注册，
  无需按服务的注册位置选择容器。方法内解析使用插件容器；
  节点/回调可用 `PluginContext.GetRequiredService<T>()`；`Context.Icons` 已弃用。
- [ ] 确认目标 SDK 和宿主支持通用 Context 服务入口；不在 RegisterService 中提前解析，
  不释放宿主管理的 Scope，卸载后不再使用旧 Context 解析服务。
- [ ] 托管任务响应任务 token，能在停止钩子执行前退出；新增 API 的依赖和
  `minSdkVersion` 与实际使用能力一致。
- [ ] 节点定时任务实现 `ISchedulerFeature.OnScheduledAsync`，按需选择入口和持久化，
  返回覆盖全部工作和取消清理的 `Task`。
- [ ] 搜索组实现 `ISearchableFeature`，手动执行的节点实现 `IInvokeFeature`，启动后调用
  `EnsureTreeLoadedAsync`。
- [ ] 使用 IUseFeature 时，必须预加载 UseCountProperty 和 LastUseTimeProperty，并按实际入口确认唯一计数方；自计数只在业务成功后 await IncreaseAsync，避免漏计与双计。
- [ ] 涉及宿主脚本或 MCP 时，核对实际 SDK / 宿主版本与工具 Schema；不要把开发用 stdio MCP 当作运行时 Host MCP。
- [ ] EAV / Memory / Setting 选择符合 [extension-properties.md](references/extension-properties.md)。
- [ ] `plugin.json` 不包含 `pluginVersion`、`releaseState`、`releaseDate`；包版本由
  NuGet SemVer 决定。
- [ ] 打包后根目录包含正确的 DLL 和 `plugin.json`，不携带宿主共享 DLL。
- [ ] SDK / 模板依赖从 nuget.org 还原；不要为 MioKit 包添加私有源或本地 nupkg。
- [ ] 异常通过 `Context.Logger` 记录，插件私有数据使用 `Context.PluginDataPath`。
- [ ] 不确定 API 时先查 [sdk-api-index.md](references/sdk-api-index.md)，不要猜测未列出的成员。
