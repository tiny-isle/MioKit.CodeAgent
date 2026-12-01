# MioKit Host MCP 与插件贡献者

**这是桌面 MioKit Host 的 MCP，不是本仓 npm 包 `@tiny-isle/miokit-mcp`。** 后者用 stdio 做插件脚手架、清单验证和打包；它不连接运行中的宿主，也不替代 Lua 工具。Host 默认关闭；在 MioKit「基础设置 → 其他 → AI 设置」开启，用界面显示的本机 Streamable HTTP 地址（默认 `http://127.0.0.1:17831/mcp`）。云电脑的回环地址不是用户 Windows 的回环地址。

## 在客户端使用宿主

- `tools/list` 获得四个固定入口：`browse`、`describe`、`call_read`、`call_write`。先 `browse({})`，再按 `module` 查局部方法；不熟悉的先 `describe` 取读写类型和输入、输出 Schema。插件启停后重新 `browse`，不要把旧目录当固定清单。
- `call_read` / `call_write` 接受 `module`、`method` 和嵌套的 `arguments`；必须匹配注册的方法读写类型。Lua 环境查询示例：

```json
{"name":"call_read","arguments":{"module":"host/lua","method":"get_lua_environment","arguments":{}}}
```

- 根据协商版本读取结果形态，检查 `isError` 与业务结果；写入须匹配用户意图，不能把解释或生成示例理解为在宿主保存或执行。脚本用法见 [Lua 脚本](lua-scripting.md)。

## 在插件中声明宿主工具

按目标包校验 SDK/宿主版本；主源码 `f71bd1a` 中的 Host MCP 插件文档要求 `plugin.json` 的 `minSdkVersion` 为 `1.4.0`。不要为普通 1.3 插件隐式升级。

```csharp
using MioKit.Sdk;

internal sealed class TextTools : IMcpToolContributor
{
    public void RegisterTools(IMcpToolRegistry registry) =>
        registry.RegisterModule(new("text", "文本处理", "处理输入文本。"),
            [new("trim_text", "去除首尾空白。", McpMethodAccess.Read, Trim)]);

    private static string Trim(string text) => text.Trim();
}
```

在现有 `RegisterService` 注册 `builder.RegisterType<TextTools>().As<IMcpToolContributor>();`。Host 以 `plugin/<插件 ID>/text` 发布模块；方法名是 `trim_text`，不要自己加所有者前缀。局部模块 ID 和方法名使用小写 ASCII 字母、数字、下划线，最多 128 字符，分别在插件与模块内唯一。用 `Read` 声明无副作用查询，用 `Write` 声明有副作用操作。描述应交代适用场景和副作用。

方法接受具名逻辑参数，可用 `Task<T>` 和可选 `CancellationToken`；插件自定义 DTO 用带 `[JsonSerializable]` 的生成上下文，通过 `McpMethodDefinition.JsonContext` 提供。保留发布产物参数名。运行时动态注册可注入插件作用域的 `IMcpToolRegistry`，由模块句柄 `RegisterMethod` 并释放相应句柄撤销。宿主在插件成功启动后发布，停用时先撤下目录并取消、等待在途工作；回调应响应取消，不使用已卸载作用域。

验收：在匹配的宿主中用无副作用输入确认 `browse → describe → call_read`；验证错用 `call_write` 返回工具错误，停用后条目消失，重启后恢复。不要为验证执行真实的写操作。对应主源码：`docs/ai/host-mcp.md`、`MioKit.Sdk/Abstractions/Mcp`、`TestPlugin/TextTools.cs`。
