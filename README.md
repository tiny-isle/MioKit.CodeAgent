# MioKit.CodeAgent

给写 MioKit 插件的 Agent 用的能力仓库：**Skill** 管约定与选型，**MCP** 管创建、校验、打包。

仓库根是一份 [Agent Plugins](https://agent-plugins.org) 包：Cursor、Codex、WorkBuddy，以及 DeepSeek Harness 上的社区 Agent Plugins Market，都可以把它当插件安装，一次拿到 Skill 和 MCP。

## 目录

```text
marketplace.json         根目录 marketplace（部分 IDE 直接读根路径）
.cursor-plugin/          Cursor marketplace + 插件清单（从文件夹导入用）
.codebuddy-plugin/       WorkBuddy / CodeBuddy marketplace + 插件清单
.claude-plugin/          Claude Code 兼容清单（供 DSH 社区 Agent Plugins Market 等）
.agents/plugins/         Codex marketplace 清单
.codex-plugin/           Codex 插件清单
plugin.json              Agent Plugins 清单（便携标准）
mcp.json                 Agent Plugins / Cursor 的 MCP 启动方式
.mcp.json                Codex / WorkBuddy / Claude 默认 MCP 启动方式（npx @tiny-isle/miokit-mcp）
mcp/                     Node.js MCP 服务（npm 包名 @tiny-isle/miokit-mcp）
skills/                  Agent Skills（插件自动发现；也是 skills.sh 入口）
```

## 开发基线

Skill 的通用基线是 MioKit 1.3 系列的公开插件 API，包括插件 Scope 服务、桌面通知、任务管理、分阶段调用快照和执行取消。NuGet 包版本以模板生成的项目引用为准；plugin.json 的最低 SDK / 宿主版本须覆盖实际使用的 API。MCP 的 npm 版本独立维护，无需与宿主版本保持相同。

Lua 与桌面 Host MCP 的新增开发约定另见 [Lua 脚本](skills/miokit-plugin-core/references/lua-scripting.md) 和 [Host MCP](skills/miokit-plugin-core/references/host-mcp.md)，这批非破坏性的 Lua 与 Host MCP 能力仍属于 MioKit 1.3 系列；不代表每个 1.3 版本都已包含这些 API，按实际公开 SDK 包和目标宿主核对。让 Agent 通过 MCP 管理已安装 MioKit 的脚本，需要单独连接桌面 Host MCP；安装本仓库的开发用 stdio MCP 不会建立此连接。

**公开文档与示例的依据：** 只引用读者可访问的公开 SDK 仓库、[MioKit.Sdk NuGet 包](https://www.nuget.org/packages/MioKit.Sdk/)和公开文档。宿主能力以已安装版本实际公布的 MCP Schema 为准。不引用私有主程序的提交号、仓库、内部路径或类型作为依据。

## 作为插件安装

这是同时获得 Skill 和 MCP 的方式。部分 IDE 直接读根目录 `marketplace.json`；Cursor 从文件夹导入时读 `.cursor-plugin/marketplace.json`；WorkBuddy 读 `.codebuddy-plugin/marketplace.json`；Codex 市场读 `.agents/plugins/marketplace.json`，安装后读 `.codex-plugin/plugin.json`。DeepSeek Harness 需先装社区 Agent Plugins Market，再按 Claude/Cursor/Codex 清单发现本仓。Skill 在 `skills/`，MCP 由 `mcp.json` / `.mcp.json` 启动。

本机需要 Node 20+ 和 .NET 10 SDK。MCP 通过已发布的 `@tiny-isle/miokit-mcp` 启动，不依赖本仓库里的 `mcp/` 源码。

### Cursor

从文件夹导入的是 marketplace（优先 `.cursor-plugin/marketplace.json`，部分客户端回退根目录 `marketplace.json`），不是根上的 `plugin.json`。

1. Customize → 从文件夹添加插件 → 选本仓库根目录。
2. 安装列出的 `miokit-code-agent`。
3. 启用 MCP `miokit-mcp`（本机需要 Node 20+）。

团队可在 Dashboard → Plugins → Import from GitHub 导入 `tiny-isle/MioKit.CodeAgent`。官方 Marketplace 上架需另提审。

### Codex / ChatGPT

把本仓库加为 marketplace 源，再安装插件：

```bash
codex plugin marketplace add tiny-isle/MioKit.CodeAgent
codex plugin add miokit-code-agent@miokit
```

或在使用方仓库写 `.agents/plugins/marketplace.json`，`source.path` 指向本插件目录。公开 Plugins Directory 上架需另提交。

### WorkBuddy / CodeBuddy

仓库必须含 `.codebuddy-plugin/marketplace.json`。把本仓库加为市场后安装插件：

```text
/plugin marketplace add tiny-isle/MioKit.CodeAgent
/plugin install miokit-code-agent@miokit-code-agent
/reload-plugins
```

本地开发可用 `/plugin marketplace add <本仓库绝对路径>`。启用插件后确认 MCP `miokit-mcp` 已启动（本机需要 Node 20+）。

### DeepSeek Harness（社区 Agent Plugins Market）

官方 DSH「自定义插件市场」要的是 `format: 1` 的 bundle `index.json`，**不是**本仓库这种 Agent Plugins 包。要在 DSH 里用本仓的 Skill / MCP，先安装社区插件 [dsh-agent-plugins-market](https://sivan757.github.io/dsh-agent-plugins-market/)：

1. Plugins → Add plugin → 输入 `dsh-agent-plugins-market` 并安装，然后重启 DSH。
2. Settings → Agent Plugins → 用 **Git 仓库地址**（HTTPS/SSH）添加本仓库为源；不要只贴单独的 `marketplace.json` URL（相对 `source` 需要完整树）。
3. 安装并启用 `miokit-code-agent` suite；在 Skills / MCP 页确认四个 `miokit-plugin-*` Skill 与 `miokit-mcp` 可用。

本仓已提供 `.claude-plugin/`、`.cursor-plugin/`、`.codex-plugin/` 与 `.agents/plugins/marketplace.json`，供该社区市场按布局发现。

## 只装 Skill

`npx skills add` **不会**安装 MCP。只需要约定文档、自己已经配好 MCP 时用：

```bash
npx skills add tiny-isle/MioKit.CodeAgent
```

只装某一个：

```bash
npx skills add tiny-isle/MioKit.CodeAgent --skill miokit-plugin-new
npx skills add tiny-isle/MioKit.CodeAgent --skill miokit-plugin-core
npx skills add tiny-isle/MioKit.CodeAgent --skill miokit-plugin-avalonia-ui
npx skills add tiny-isle/MioKit.CodeAgent --skill miokit-plugin-webview2
```

| Skill | 何时用 |
|-------|--------|
| `miokit-plugin-new` | 尚无插件解决方案，要新建 |
| `miokit-plugin-core` | 已有 `plugin/`，写 SDK / 节点 / 搜索 / 服务 / 打包 |
| `miokit-plugin-avalonia-ui` | `.axaml`、Avalonia、Shadcn 主题、Dialog、Preview |
| `miokit-plugin-webview2` | `MioWebview2`、`JsService`、Vue、`vue-ui`、前端打包 |

## 只配 MCP

已经通过插件装过 MCP 时不必再写一遍。未装插件、只想给现有客户端加工具时，在客户端 MCP 配置里加入：

```json
{
  "mcpServers": {
    "miokit-mcp": {
      "command": "npx",
      "args": ["-y", "@tiny-isle/miokit-mcp"]
    }
  }
}
```

本仓库开发（改 MCP 代码不必先发版）：

```bash
cd mcp
npm install
npm start
```

开发、发布、工具表与 Inspector 见 [mcp/README.md](mcp/README.md)。

## 分工

Agent **读** skill 做选型；**调** MCP 做环境检查、创建插件、生成 GUID、校验清单、打包并验包。打好的 `.nupkg` 如何上传由用户决定。工具表见 [mcp/README.md](mcp/README.md)。
