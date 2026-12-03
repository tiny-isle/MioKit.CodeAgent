# Ti.Avalonia.Shadcn 窗口毛玻璃

## 依赖与边界

- `WindowGlass` 从 `Ti.Avalonia.Shadcn 1.3.2` 起支持。当前版本查 [NuGet](https://www.nuget.org/packages/Ti.Avalonia.Shadcn/)，以项目实际还原的包和宿主兼容性为准，不因这个示例统一升级依赖，也不要把 Shadcn 包版本直接当作 `minSdkVersion` 或 `minHostVersion`。
- `WindowGlass.IsEnabled` 用在插件**自己拥有的顶层窗口**，通常是 `shad:ShadWindow`，也支持普通 Avalonia `Window`。嵌入宿主的 `UserControl`、Preview 和 Dialog 内容只适配继承的状态，不获取并改写宿主的窗口。插件沿用宿主的 `ShadTheme`；独立的预览应用才自行注册。
- 这是平台窗口背板模糊，不是把整窗或内容设成半透明，也不是窗口内某个控件的 `BackdropEffect`。不要用根窗口 `Opacity` 来模拟玻璃，否则前景和交互状态也会一起变淡。

## 请求与实际效果

在现有 `ShadWindow` 根元素保留 `PluginWindowBehavior`、编译绑定和窗口设置，追加这两个属性（已声明命名空间时不重复加）：

```xml
xmlns:shad="https://github.com/tiny-isle/Ti.Avalonia.Shadcn"
shad:WindowGlass.IsEnabled="{Binding IsGlassEnabled}"
```

`IsGlassEnabled` 是可通知变更的 bool；开关用 `IsChecked="{Binding IsGlassEnabled, Mode=TwoWay}"`。C# 公共 API 位于 `Ti.Avalonia.Shadcn.AttachedProperties`，例如 `WindowGlass.SetIsEnabled(window, true)`，用于没有现有属性绑定的命令式入口。

| 观察项 | 含义 |
| --- | --- |
| `WindowGlass.IsEnabled` | 是否请求毛玻璃。Windows 下自动请求 `AcrylicBlur → Blur → Transparent`。 |
| `ActualTransparencyLevel` | 平台实际返回的效果，用于定位请求未生效的原因。 |
| `WindowGlass.IsActive` | 已启用且实际为 `AcrylicBlur` 或 `Blur`；可继承到子控件。仅 `Transparent` 不算玻璃，应回到普通主题表面。 |

自定义表面按实际状态选样式，在常态先提供普通语义画刷，然后按需追加以下样式（不要在目标 Border 上用本地 `Background` 覆盖样式）：

```xml
<Style Selector="Border.glass-panel[(shad|WindowGlass.IsActive)=True]">
    <Setter Property="Background" Value="{DynamicResource ShadGlassPanelBrush}" />
</Style>
```

C# 读取实际状态用 `WindowGlass.GetIsActive(control)`，不用读取开关代替。如果确实要指定一种模糊，可在插件自有窗口本地绑定 `TransparencyLevelHint`（`IReadOnlyList<WindowTransparencyLevel>`）。本地值优先于库的自动模式；若希望关开关时同时停止本地请求，该绑定必须在关闭时也切换为非模糊。没有明确需求时交给 `WindowGlass` 自动管理。

## 配色与验收

- 内置控件先用库主题。自绘时按绘制层使用 `DynamicResource`：窗口 `ShadGlassWindowBrush`、面板 `ShadGlassPanelBrush`、凸起面 `ShadGlassRaisedBrush`、输入区 `ShadGlassFieldBrush`。不要直接对所有背景与边框套统一透明度；根据实际叠在下面的表面检查文字、细线与焦点对比。
- 只在玻璃激活时覆写某个窗口的颜色，可用 `WindowGlass.Resources`；每个窗口提供独立、尚无 Owner 的资源字典，不把同一个字典挂到多个窗口。需要给普通态也生效的资源才放普通 `Window.Resources`。
- 窗口内浮层和独立 `PopupRoot` 都要测。弹出菜单及轻量弹层用 `ShadGlassPopupBrush`；窗口内 Dialog/Drawer/Toast 使用 `ShadGlassOverlayBrush`，Dialog/Drawer 的遮罩用 `ShadGlassScrimBrush`。分别检查打开时的主题切换、Esc 和焦点恢复。
- 开关开启但看不到玻璃时，先查 `ActualTransparencyLevel`，再查是否本地设置了 `TransparencyLevelHint`、根窗口 `Background` 或有不透明内容盖住背板。测试普通/玻璃、浅/深、开/关与不支持模糊的回退。Headless 适合检查资源和样式，不证明 Windows 原生模糊；实际桌面另测不同背景与缩放。
