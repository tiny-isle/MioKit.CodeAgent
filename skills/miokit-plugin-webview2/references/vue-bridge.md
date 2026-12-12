# WebView2 + Vue 3（vue-bridge）UI

插件可用 **Vue 3 + shadcn-vue** 作为 UI 层，**.NET 承载业务逻辑**，通过 WebView2 与 `ServiceBridge` 双向通信——类似 WPF MVVM，但 View 是 Vue 组件，ViewModel 是带 `[JsService]` 的 C# 服务。

`dotnet new miokit-plugin-webview2` 创建的项目已内置 `plugin/vue-ui/`。前端 UI、主题、组件与
快捷键的开发规范见 [vue-ui.md](vue-ui.md)；**构建产物**由 csproj 复制 `ui/dist/**` 到输出目录。

**路径约定：**

| 阶段 | 路径 |
|------|------|
| 前端源码与开发 | `plugin/vue-ui/`（`pnpm dev` / `pnpm build`） |
| 发布静态资源 | `plugin/ui/dist/`（模板 Vite `outDir` 已指向 `../ui/dist`；csproj `Content Include="ui\dist\**"`） |
| 运行时加载 | 当前插件 `IPluginContext.PluginPath` 下 `ui/dist/index.html` |

---

## 1. 架构概览

```
┌─────────────────────────────────────────────────────────────┐
│  Vue 3 组件（Reka UI / shadcn-vue + Tailwind）               │
│  useService / useObservableProperty / useObservableCollection│
└──────────────────────────┬──────────────────────────────────┘
                           │ vue-bridge（window.VueDotnetBridge）
┌──────────────────────────▼──────────────────────────────────┐
│  DotnetBridge (bridge.js)  ← window.chrome.webview.postMessage│
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│  MioWebview2 → ServiceBridge → [JsService] C# 服务           │
│  CommunityToolkit.Mvvm ObservableObject / ObservableProperty │
└─────────────────────────────────────────────────────────────┘
```

| 层 | 技术 | 职责 |
|----|------|------|
| View | Vue 3 + shadcn-vue | 界面、交互 |
| 桥接 | `src/lib/vue-bridge/` | 组合式 API，属性/集合/事件同步 |
| 宿主控件 | `MioWebview2` | WebView2 嵌入、虚拟主机、主题同步 |
| ViewModel | `[JsService]` + MVVM Toolkit | 业务逻辑、原生 API、持久化 |

**核心原则**：C# 中 `ObservableProperty` / `ObservableCollection` 变更 → 自动推送 Vue 重渲染，无需 REST、无需手写轮询。`[JsService]` 对外 API 支持**同步方法、标准 Task/ValueTask 异步方法、属性、可通知属性/列表、`EventHandler` 事件**（§4.0）。

---

## 2. 前端工程（WebView2 模板）

`miokit-plugin-webview2` 模板已包含 `vue-ui/` 与示例 `Views/`、`Services/`，创建项目后安装依赖即可开发：

```bash
cd plugin/vue-ui
pnpm install
```

开发模式：

```bash
cd plugin/vue-ui
pnpm dev
```

发布构建：

```bash
cd plugin/vue-ui
pnpm build
```

Vue 工程、主题、组件与快捷键规范见 [vue-ui.md](vue-ui.md)。

## 3. 生成项目的入口

| 文件或目录 | 用途 |
|---|---|
| `plugin/Views/PluginWebView.cs` | C# 创建 `MioWebview2` 控件，初始化桥接、导航并在卸载时停止。 |
| `plugin/Services/` | `TimerJsService.cs`、`BridgeTestService.cs` 和快捷键演示。业务服务通过插件注册器登记。 |
| `plugin/vue-ui/src/` | 页面、组件、路由和桥接。可从 `views/BridgeTest.vue` 对照服务调用。 |
| `plugin/ui/dist/` | `pnpm build` 输出，随插件复制和打包。 |

已有项目按实际生成的文件与依赖调整。下文以 C# 创建控件的模板为例。

## 4. C# 端：服务与桥接

### 4.0 JsService API 约束（硬限制）

`ServiceBridge` 仅反射并桥接下表成员。**`[JsService]` 类中不要声明超出此范围的公开 API**，否则元数据异常、调用无响应或事件无法订阅。

| 类型 | C# 要求 | Vue 侧 |
|------|---------|--------|
| **同步方法** | `public`，返回类型可 JSON 序列化（`void` / 值类型 / `string` 等） | `await vm.Methods.Save()` |
| **异步方法** | `public Task` / `Task<T>` / `ValueTask` / `ValueTask<T>`；`T` 可 JSON 序列化 | `await vm.Methods.SaveAsync()` |
| **属性** | `public` get/set | `vm.Properties.Title`、`vm.setProperty('Title', v)` |
| **可通知属性** | `[ObservableProperty]` 或 `INotifyPropertyChanged`（继承 `ObservableObject`） | 自动 `propertyChangeFired` |
| **可通知列表** | `public ObservableCollection<T>` | `vm.Collections.Items`、`useObservableCollection` |
| **事件** | `event EventHandler` 或 `event EventHandler<TArgs>`（`TArgs` 须可序列化） | `useServiceEvent(vm, 'Xxx', fn)` |

**禁止写入 `[JsService]` 的公开成员：**

| ❌ 禁止 | 原因 |
|--------|------|
| `async void` 方法 | 无法等待完成或观察异常；改为 `Task` / `ValueTask` |
| 自定义 awaitable、`IAsyncEnumerable<T>` | bridge 只识别标准 Task/ValueTask，流式协议不在当前契约内 |
| 自定义委托事件（`event Action`、`event Func<>`、非 `EventHandler` 签名的 delegate） | `ServiceBridge` 仅按 `EventHandler` 模式订阅并转发 |
| `[RelayCommand]` 等源生成命令 | 非对外 `public` 方法，与 `Methods.Xxx()` 约定不符 |
| 同名重载、依赖调用方省略参数 | 桥接按方法名查找，元数据不传递默认值。使用独立名称，调用方显式传齐参数。 |

一次请求/响应应直接返回 Task/ValueTask；无泛型结果时 Vue Promise resolve 为 `null`，fault/cancel 时 reject。bridge 不自动注入 `CancellationToken`，也不提供远程取消或默认超时。需要进度、单飞或长后台任务时，使用同步入口返回 `operationId`，再通过 `EventHandler<T>` 完成事件通知。

### 4.1 定义 JsService（ViewModel）

参考生成项目 `plugin/Services/TimerJsService.cs`：

```csharp
using MioKit.Webview2.Core;

[JsService("MyUiService")]
public partial class MyUiService : ObservableObject
{
    [ObservableProperty] private string title = "";

    public ObservableCollection<TableRowItem> Items { get; } = new();

    public async Task<SaveResultDto> SaveAsync(SaveRequestDto request)
    {
        var result = await SaveCoreAsync(request);
        return new SaveResultDto(result.Success, result.Message);
    }

    public event EventHandler? Saved;

    protected virtual void OnSaved() => Saved?.Invoke(this, EventArgs.Empty);
}
```

| 约定 | 说明 |
|------|------|
| `[JsService("名称")]` | Vue 侧 `DotnetBridge.getService('MyUiService')` |
| `[ObservableProperty]` | 生成 `Title` + `OnTitleChanged`，Vue 可订阅 |
| `ObservableCollection<T>` | 用 `useObservableCollection` 同步列表 |
| 同步返回值或标准 Task/ValueTask 方法 | Vue `await vm.Methods.SaveAsync(request)` |
| `event EventHandler` / `EventHandler<T>` | Vue `useServiceEvent(vm, 'Saved', fn)` |

服务须注册到 **Microsoft DI**，并在 `InitializeBridgeAsync` 传入：

```csharp
services.AddSingleton<MyUiService>();
await webView.InitializeBridgeAsync(services, serviceProvider);
```

### 插件任务与通知的注入

任务服务和宿主 Toast 都需要目标宿主提供相应服务。引入版本及生命周期分别见
[managed-tasks.md](../../miokit-plugin-core/references/managed-tasks.md) 和
[toast.md](../../miokit-plugin-core/references/toast.md)。

```csharp
using MioKit.Sdk;
using MioKit.Webview2.Core;

[JsService("PluginFeedback")]
public sealed class PluginFeedbackJsService(IMioTaskService tasks, IToastService toasts)
{
    public Guid NotifySaved() => toasts.Show("保存成功", ToastLevel.Success);

    public Task<string> ReadAsync(string path) => tasks.RunAsync(
        new MioTaskOptions { Name = "读取文件", Description = path },
        ct => File.ReadAllTextAsync(path, ct));
}
```

在插件 `RegisterService` 中与现有服务一起登记 `services.AddSingleton<PluginFeedbackJsService>();`。沿用模板传给视图的服务描述和插件 `IServiceProvider`，由插件作用域解析带有任务、通知依赖的实例。不要在视图内另建空容器、释放借用的插件 provider，或用根容器绕过插件归属。

Vue 通过 `useBridgeService('PluginFeedback')` 取得 Store，服务就绪后调用 `await vm.Methods.NotifySaved()` 或 `await vm.Methods.ReadAsync(path)`。公开方法只接受和返回可序列化数据，控件和委托留在 C#。

bridge 不注入 `CancellationToken`，因此上例不对外暴露 token；任务委托使用宿主提供的
token，插件停止时仍能协作取消。页面单独关闭不等于插件停止，需要页面级取消时由业务
显式维护操作 ID/取消入口。委托、进度与自定义 Avalonia 内容在 C# 侧构建。

### 4.2 Avalonia 嵌入 MioWebview2

按 `plugin/Views/PluginWebView.cs` 的加载顺序接入。构造时接收 `IPluginContext`、桥接描述集合和插件服务提供程序。`Loaded` 中等待 `InitializeBridgeAsync` 完成，再确认视图仍处于加载状态并设置 `Source`。在 `Unloaded` 中取消后续导航并等待 `StopAsync()`，记录异常。

页面路径以 `IPluginContext.PluginPath` 为根。模板优先加载 `ui/dist/index.html`，只有 Debug 缺少该文件时才回退到 `http://localhost:5173`。Release 缺文件时检查前端构建和打包内容。

| API | 说明 |
|-----|------|
| `EnsureCoreWebView2Async()` | 等待 WebView2 就绪 |
| `InitializeBridgeAsync(services, provider)` | 创建 `ServiceBridge`，扫描 `[JsService]` |
| `Source` | 本地 `file://` 时映射为虚拟主机 `https://miokit.locale/index.html` |

`MioWebview2` 还会自动把 `MioAppContext.Current.Environment.JavaScriptRuntimeDirectory`
映射为 `https://jsruntime.local/`。插件无需自行配置这个虚拟主机；共享 Monaco 和其他
大型前端依赖的目录、打包与版本规则见 [javascript-runtime.md](javascript-runtime.md)。

**DEBUG**：桥接就绪后可 `OpenDebugWindow()`（F10 调试面板）。

### 4.3 主题同步

`MioWebview2` 设置 WebView2 `PreferredColorScheme`；Vue 侧通过 `window.setColorTheme(payload)` 同步 Avalonia `ShadColorTheme` 色板（实现于 `src/lib/colorTheme.js`）。调用时机、颜色格式和语义 CSS 映射见 [vue-ui.md](vue-ui.md)。

Avalonia 壳层 AXAML 主题见 `miokit-plugin-avalonia-ui`。

---

## 5. 打包与输出

前端构建、`ui/dist` 输出目录、csproj 的 `CopyToOutputDirectory` / `Pack` 配置和发布检查
见 [webview2-packaging.md](webview2-packaging.md)。

---

## 6. Vue 端：vue-bridge 速查

桥接位于 `plugin/vue-ui/src/lib/vue-bridge/`。在 `main.js` 中**必须**通过 `setupVueBridge()` 动态加载（勿静态 import `bridge-vue.js`，否则 `window.Vue` 未就绪）：

```javascript
import { setupVueBridge } from '@/lib/vue-bridge/setup';

async function bootstrap() {
  await setupVueBridge(); // → window.DotnetBridge、window.VueDotnetBridge
  // createApp ...
}
bootstrap();
```

### 6.1 组件中使用 Store

模板在 `@/composables/useDotnetBridge` 封装了 Vue API。以下示例使用 `BridgeTestService.cs` 中的实际服务和事件。

```vue
<script setup>
import { ref } from 'vue'
import {
  useBridgeService,
  useBridgeServiceEvent,
  useBridgeTransientService,
} from '@/composables/useDotnetBridge'

const vm = useBridgeService('BridgeTestService')
const sessionId = ref('demo')
const session = useBridgeTransientService('BridgeTestSessionService', () => [sessionId.value])
useBridgeServiceEvent(vm, 'MessageReceived', message => console.log(message))
</script>

<template>
  <p v-if="vm._error || vm._offlineMessage">{{ vm._error || vm._offlineMessage }}</p>
  <p v-else-if="vm._loading">加载中…</p>
  <template v-else>
    <input :value="vm.Properties.Title" @input="vm.setProperty('Title', $event.target.value)" />
    <button @click="vm.Methods.FireEvent('示例')">发送事件</button>
    <p>{{ session.Properties.Label }}</p>
    <ul><li v-for="row in vm.Collections.Items" :key="row.id">{{ row.name }}</li></ul>
  </template>
</template>
```

### 6.2 直接使用服务代理

`useService` 返回响应式 Store。`getService` 返回原始服务代理，适合一次性调用。底层 `useObservableProperty` 和 `useObservableCollection` 也需要代理，不能直接传入 Store。需要等待保存结果时，显式调用返回结果的方法。

```javascript
const service = await window.DotnetBridge.getService('BridgeTestService')
const title = await service.GetTitle()
const reply = await service.DelayedEcho(title, 100)
```

## 7. API 对照表

| 能力 | Vue | C#（须符合 §4.0） |
|------|-----|-------------------|
| 属性同步 | `useObservableProperty(s, 'Name')` | `[ObservableProperty] private T name` |
| 集合同步 | `useObservableCollection(s, 'Items')` | `ObservableCollection<T>` |
| 方法调用 | `await vm.Methods.SaveAsync()` | `public Task<T> SaveAsync()`；也支持同步、ValueTask 与无泛型结果 |
| Singleton | `useService('Name')` | `services.AddSingleton<T>()` |
| Transient | `useTransientService('Name', () => [id])` | `services.AddTransient<T>()` |
| 事件 | `useServiceEvent(vm, 'Stopped', fn)` | `event EventHandler` / `EventHandler<T>`（**非**自定义 delegate） |
| 写属性 | `vm.setProperty('Title', v)` | 自动生成 `SetTitle` |

---

## 8. 开发与调试

```bash
cd plugin/vue-ui
pnpm dev      # http://localhost:5173 — 浏览器中 bridge 不可用
pnpm build    # 输出到 ../ui/dist，即 plugin/ui/dist/
```

启动 Vite 后若仍看到旧页面，先按第 4.2 节核对实际导航地址，确认是否加载了已构建的页面。

须在 **WebView2 环境**（`window.chrome.webview` 存在）中测试桥接；浏览器单独打开无法连 .NET。

---

## 9. 插件约定

| ✅ 应做 | ❌ 禁止 |
|--------|--------|
| 业务逻辑放在 `[JsService]` C# 类 | 在 Vue 里直接访问文件系统/Win32 |
| 异步方法仅返回 Task/ValueTask 标准形态；结果 DTO 可序列化 | `async void`、自定义 awaitable、自定义 delegate 事件、`[RelayCommand]` |
| UI 用模板 `components/ui/` + 业务 views | 绕过桥接自己写 `postMessage` |
| `InitializeBridgeAsync` 传入完整 DI | 未注册就 `getService` |
| `pnpm build` 后确保 `plugin/ui/dist/` 存在（csproj 复制到输出） | 把 `node_modules` 打进插件 |
| 界面文案直接写中文 | 引入 i18n（模板约定不用国际化） |

---

## 10. 相关资源

| 资源 | 说明 |
|------|------|
| [vue-ui.md](vue-ui.md) | 内置的 Vue UI、主题、组件与快捷键规范 |
| 生成项目 `plugin/Views/`、`plugin/Services/` | C# `[JsService]` 与控件示例 |
| `miokit-plugin-core` 的 `nuget.md` | `MioKit.Webview2` NuGet 依赖与加载边界 |
