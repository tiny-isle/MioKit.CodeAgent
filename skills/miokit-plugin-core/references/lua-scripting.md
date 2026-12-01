# MioKit Lua 脚本

基于 MioKit 主源码 `f71bd1a` 的 SDK 和宿主实现，不保证目标机器装的是同一版本。插件 API 对照主源码的 SDK 1.4.0 和 TestPlugin 最低版本，使用前确认实际依赖及宿主支持。代码引用实际 SDK 契约；操作已安装宿主以它返回的环境与 Schema 为准。

## 写宿主脚本

1. 连接 [MioKit Host MCP](host-mcp.md)；用 `call_read` 查询 `host/lua` 的 `get_lua_environment`，再用 `get_lua_reference` 查具体符号（如 `arguments: {"query":"mio.storage.get"}`）。未知方法先 `describe`。无法连接时，按同版本源码手册核对，不要臆造函数。
2. 写好后用 `validate_lua_script` 校验源码（仅编译，不执行）；仅在用户要求保存或修改时使用 `create_lua_script` 或 `update_lua_script`。用列表/详情查 ID，不能靠同名脚本猜测。创建重试前先查是否已经保存；保存、修改不会运行脚本。
3. 使用最少权限。新脚本默认无敏感权限；实时剪贴板、主动取词、窗口、键鼠、资源管理器、网络、环境变量、插件对象分别授权。保留旧脚本权限的源码更新不是新的授权；若要增减权限，须按用户明确批准的脚本和权限 ID 调用 `update_lua_script_permissions`。触发快照 `mio.context` 不等于实时访问。
4. 引擎采用 UTF-16 字符串模式（`#"中" == 1`、`#"😀" == 2`）；源码和输出配额按 UTF-8 字节。整段默认 30 秒，单次 HTTP 超时不能超越脚本剩余时长。用 `mio.require("text.utils")` 加载已命名的宿主脚本库，不假定标准 `require` 可用。脚本共享变量用 `mio.storage.get_shared` 等；MCP 更新/删除共享变量须原样提交读回的 `expectedValueJson`，遇冲突重读。

## 插件向 Lua 提供对象，或程序化执行

从插件 DI 注入 `ILuaScriptService`（也可通过 `Context.GetRequiredService<ILuaScriptService>()` 获取）；不直接引入 Lua-CSharp 或操纵宿主 Lua 运行时。常规注册放在插件生命周期组件的 `StartAsync` 中。默认 `LuaObjectScope.Private`；确需开放给宿主和其他插件时才使用 `Host`，调用仍需 `PluginObjects` 权限。`mio` 是保留名。需要 IDE 提示时使用：

```csharp
// lua 由插件 DI 注入；示例位于生命周期组件。
lua.RegisterObjectWithDocumentation("example_text",
    new Dictionary<string, LuaScriptMethodDefinition>
    {
        ["hello"] = new((_, token) =>
        {
            token.ThrowIfCancellationRequested();
            return ValueTask.FromResult<JsonElement?>(
                JsonSerializer.SerializeToElement("hello"));
        }, [], "返回问候文本。", "string")
    },
    LuaObjectScope.Private);
```

参数按位置用 `IReadOnlyList<JsonElement>` 传入，返回独立 `JsonElement` 或 `null`；回调可并发并在后台运行，响应取消，需要 UI 时切换 Dispatcher。参数文档 `null` 是未知，`[]` 是无参数。保留返回的 `IDisposable` 可提前撤销，插件停止时宿主撤销；不要缓存跨启动代次的服务或执行对象。

程序化运行用 `CreateExecution(source, options)` 创建一次性执行实例，`await execution.RunAsync(token)`，按 `LuaScriptResult.Status` 分流（包括编译失败、执行失败、取消、超时、并发满）；不要忽略状态或重复运行同一个实例。需原始触发信息时显式传 `LuaExecutionOptions.InvocationContext`，只传本次需要的权限。未保存的程序化脚本与宿主保存节点不同，不能假定有持久存储或脚本库解析器。

主源码入口：`docs/lua-scripting/sdk-api.md`、`docs/ai/host-mcp.md`、`MioKit.Sdk/Abstractions/Scripting/LuaScriptService.cs`、`TestPlugin/TextTools.cs`。
