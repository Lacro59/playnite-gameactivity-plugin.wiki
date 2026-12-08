# Addition in a custom theme

For general instructions on how to integrate plugins into Playnite custom themes, refer to the official documentation:

- [Playnite Theme Extension Integration Guide](https://api.playnite.link/docs/tutorials/themes/extensionIntegration.html)

Example theme with GameActivity slots: [playnite-defaultextend-theme](https://github.com/Lacro59/playnite-defaultextend-theme).

Quick links:

- [Home](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki)
- [Theme modders guide](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Theme-modders-guide)
- [Theme chart keys](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Theme-chart-keys)
- [Troubleshooting](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Troubleshooting)

---

## Specific Plugin Resources

To integrate **GameActivity** into your theme, you will need the following identifiers:

- **Plugin ID**: `afbb1a0d-04a1-4d0c-9afa-c6e42ca855b4` (used with `{PluginStatus}`)
- **SourceName**: `GameActivity` (used with `{PluginSettings}`)

### Integration sanity checklist

Before troubleshooting deeper, verify these basics:

- `Plugin=GameActivity` is used exactly in bindings.
- `ContentControl x:Name` matches one of the registered names exactly.
- The matching `EnableIntegration...` setting is enabled in plugin settings.
- Test on a game that actually has GameActivity sessions (`HasData`) and, for the log chart, hardware log data (`HasDataLog`).

---

### 1. Plugin Settings

These properties are accessible through:

```text
{PluginSettings Plugin=GameActivity, Path=SettingName}
```

| Setting Property                 | Type | Default | Description                                              |
| -------------------------------- | ---- | ------- | -------------------------------------------------------- |
| `EnableIntegrationButton`        | bool | true    | Displays or hides the plugin button in game details.     |
| `EnableIntegrationButtonDetails` | bool | false   | Displays or hides extra detail content on the button.    |
| `EnableIntegrationChartTime`     | bool | true    | Displays or hides the session playtime chart control.    |
| `EnableIntegrationChartLog`      | bool | true    | Displays or hides the hardware-log chart control.        |

Related sizing flags (also under `{PluginSettings}`) include `ChartTimeHeight`, `ChartLogHeight`, `ChartTimeVisibleEmpty`, and `ChartLogVisibleEmpty`. Prefer setting height in plugin settings; you may still constrain layout with `MinHeight` / `MaxHeight` on the hosting control.

---

### 2. Selected Game Data

These properties correspond to the currently selected game and are exposed through:

```text
{PluginSettings Plugin=GameActivity, Path=Property}
```

| Data Property         | Type   | Description                                                      |
| --------------------- | ------ | ---------------------------------------------------------------- |
| `HasData`             | bool   | Indicates whether the selected game has session activity data.   |
| `HasDataLog`          | bool   | Indicates whether the selected game has hardware log samples.    |
| `LastDateSession`     | string | Date of the last recorded session.                               |
| `LastDateTimeSession` | string | Date and time of the last recorded session.                      |
| `LastPlaytimeSession` | string | Formatted playtime of the last recorded session.                 |
| `AvgFpsAllSession`    | int    | Average FPS across recorded sessions (when logs exist).          |
| `RecentActivity`      | string | Recent-activity summary (for example hours over the last weeks). |

---

### 3. UI Controls

To display the built-in plugin UI components, insert a `ContentControl` with one of the registration names below. Enable the matching `EnableIntegration...` setting (see [Plugin Settings](#1-plugin-settings)).

| Control            | `ContentControl` `x:Name`      | Setting toggle               |
| ------------------ | ------------------------------ | ---------------------------- |
| Action button      | `GameActivity_PluginButton`    | `EnableIntegrationButton`    |
| Session time chart | `GameActivity_PluginChartTime` | `EnableIntegrationChartTime` |
| Hardware log chart | `GameActivity_PluginChartLog`  | `EnableIntegrationChartLog`  |

#### Visibility helpers

Show a block only when the plugin is installed:

```xml
<StackPanel Visibility="{PluginStatus Plugin=afbb1a0d-04a1-4d0c-9afa-c6e42ca855b4, Status=Installed}">
</StackPanel>
```

If the matching integration toggle is off, the plugin collapses the control. You can also mirror visibility:

```xml
<StackPanel Visibility="{Binding ElementName=GameActivity_PluginChartTime, Path=Visibility}">
</StackPanel>
```

#### `PluginButton`

Action button that opens GameActivity game data. Optional details via `EnableIntegrationButtonDetails`.

```xml
<ContentControl x:Name="GameActivity_PluginButton" />
```

<!-- SCREENSHOT: images/addition-plugin-button.png | PluginButton — default and details variants -->

#### `PluginChartTime`

Playtime / session chart for the selected game.

```xml
<ContentControl x:Name="GameActivity_PluginChartTime" />
```

Height is managed in plugin settings (`ChartTimeHeight`); you can still set `MinHeight` / `MaxHeight` in the theme.

To restyle axis labels and separators (especially in fullscreen), see [Theme chart keys](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Theme-chart-keys).

<!-- SCREENSHOT: images/addition-plugin-chart-time.png | PluginChartTime — session playtime chart in game details -->

#### `PluginChartLog`

Hardware / FPS log chart for the selected game (requires a configured provider and logged samples).

```xml
<ContentControl x:Name="GameActivity_PluginChartLog" />
```

Height is managed in plugin settings (`ChartLogHeight`); you can still set `MinHeight` / `MaxHeight` in the theme.

Per-metric series colours use optional `GameActivityCpuBrush`, `GameActivityGpuBrush`, … keys — see [Theme chart keys](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Theme-chart-keys).

<!-- SCREENSHOT: images/addition-plugin-chart-log.png | PluginChartLog — hardware metrics chart in game details -->

---

### 4. Custom Integration Examples

#### Custom clickable button

Use the name `PART_CustomGameActivityButton` on any WPF `Button` to open the GameActivity game data window:

```xml
<Button Name="PART_CustomGameActivityButton">
    <StackPanel Orientation="Horizontal">
        <TextBlock Text="Last session: " />
        <TextBlock Text="{PluginSettings Plugin=GameActivity, Path=LastPlaytimeSession}" />
    </StackPanel>
</Button>
```

<!-- SCREENSHOT: images/addition-custom-button.png | Custom PART_CustomGameActivityButton example -->

#### Show content only when the game has activity data

```xml
<StackPanel>
    <StackPanel.Style>
        <Style TargetType="StackPanel">
            <Setter Property="Visibility" Value="Collapsed" />
            <Style.Triggers>
                <DataTrigger Binding="{PluginSettings Plugin=GameActivity, Path=HasData}" Value="True">
                    <Setter Property="Visibility" Value="Visible" />
                </DataTrigger>
            </Style.Triggers>
        </Style>
    </StackPanel.Style>
    <ContentControl x:Name="GameActivity_PluginChartTime" />
</StackPanel>
```

---

## Related

- [Theme modders guide](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Theme-modders-guide)
- [Theme chart keys](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Theme-chart-keys)
- [Use localization string in a custom theme](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Use-localization-string-in-a-custom-theme)
- [Use font in a custom theme](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Use-font-in-a-custom-theme)
- [Troubleshooting](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Troubleshooting)
