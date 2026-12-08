# Theme chart keys

GameActivity exposes named resource keys so theme authors (desktop and fullscreen) can restyle chart labels, separators, series accents, and hardware-log colours without patching the plugin.

Fullscreen themes typically host plugin controls in a named `ContentControl`. Put the brushes on that control's `Resources` (or any ancestor) so `TryFindResource` finds them when the chart loads.

Quick links:

- [Home](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki)
- [Theme modders guide](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Theme-modders-guide)
- [Addition in a custom theme](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Addition-in-a-custom-theme)
- [Troubleshooting](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Troubleshooting)

## Chart chrome (`GameActivityChart*`)

| Key                                | Affects                                                                  | Fallback order                                              |
| ---------------------------------- | ------------------------------------------------------------------------ | ----------------------------------------------------------- |
| `GameActivityChartForegroundBrush` | Axis label text                                                          | `TextBrush` → LiveCharts grey `#AAAAAA`                     |
| `GameActivityChartSeparatorBrush`  | Axis separator / grid strokes                                            | `TextBrushDarker` → `#F0F0F0`                               |
| `GameActivityChartSeriesBrush`     | Default series fill/stroke when no store or game colour applies          | Plugin setting `ChartColors` → `#2195f2`                    |

Axis typography uses the keyed style `GameActivityChartAxisStyle` (`FontFamily`, `FontSize`, `TextBrush`). Themes do not need to redefine that style for colour overrides.

### Fullscreen example — session chart

```xml
<ContentControl x:Name="GameActivity_PluginChartTime">
  <ContentControl.Resources>
    <SolidColorBrush x:Key="GameActivityChartForegroundBrush" Color="#FFE0E0E0" />
    <SolidColorBrush x:Key="GameActivityChartSeparatorBrush" Color="#FF888888" />
  </ContentControl.Resources>
</ContentControl>
```

The same keys work on desktop if you merge them into application or control resources.

## Hardware log series (`PluginChartLog`)

Optional per-metric colours (hex fallbacks apply when the key is absent):

| Key                                      | Typical metric     | Fallback    |
| ---------------------------------------- | ------------------ | ----------- |
| `GameActivityCpuBrush`                   | CPU usage          | `#FF2979FF` |
| `GameActivityGpuBrush`                   | GPU usage          | `#FFFF5252` |
| `GameActivityRamBrush`                   | RAM usage          | `#FFFFD740` |
| `GameActivityFpsBrush`                   | FPS                | `#FF69F0AE` |
| `GameActivityCpuTBrush`                  | CPU temperature    | `#FF82B1FF` |
| `GameActivityGpuTBrush`                  | GPU temperature    | `#FFFF8A80` |
| `GameActivityCpuPBrush`                  | CPU power          | `#FFBBDEFB` |
| `GameActivityGpuPBrush`                  | GPU power          | `#FFFFCDD2` |
| `GameActivityFps1PercentLowBrush`        | FPS 1% low         | `#FF00BFA5` |
| `GameActivityFps0Point1PercentLowBrush`  | FPS 0.1% low       | `#FF00E676` |

## Shared chart tooltips (`CommonToolTip*`)

Livecharts tooltips shared by Lacro59 plugins that embed `playnite-plugincommon` read:

| Key                            | Role                    | Default                        |
| ------------------------------ | ----------------------- | ------------------------------ |
| `CommonToolTipBackgroundBrush` | Tooltip background      | Theme `PopupBackgroundColor`   |
| `CommonToolTipBorderBrush`     | Tooltip border          | Theme `PopupBorderColor`       |
| `CommonToolTipForeground`      | Emphasised value text   | Theme `TextColor`              |
| `CommonToolTipCornerRadius`    | Corner radius           | `4`                            |
| `CommonToolTipBorderThickness` | Border thickness        | `2`                            |
| `CommonToolTipPadding`         | Padding                 | `10,10`                        |

Overriding `CommonToolTip*` at application level changes tooltips in **every** plugin that loads the shared dictionary. Prefer Playnite popup / text theme colours unless you intentionally restyle all chart tooltips.

## Notes

- Game and category colours (Gantt, pie, named bars) come from a shared categorical palette keyed by name — not from `GameActivityChart*` brushes.
- Store / source colours still use plugin settings (`StoreColors` / `ChartColors`).
- Do not rely on an implicit `lvc:Axis` style: GameActivity applies a **keyed** axis style only inside its own chart controls.

## Related

- [Theme modders guide](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Theme-modders-guide)
- [Addition in a custom theme](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Addition-in-a-custom-theme)
- [Troubleshooting](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Troubleshooting)
