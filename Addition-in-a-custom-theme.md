You can see a example with [https://github.com/Lacro59/playnite-defaultextend-theme](https://github.com/Lacro59/playnite-defaultextend-theme).

# Differents resources disponible with _[PluginSettings](https://playnite.link/docs/devel/tutorials/extensions/customUiIntegration.html#plugin-settings)_

The _SourceName_ for the plugin is **GameActivity**

### Plugin settings

| CustomOption                   | Type                   | Default       | Description                                                   |
| ------------------------------ | ---------------------- | ------------- | ------------------------------------------------------------- |
| EnableIntegrationButton        | bool                   | false         | Parameters to display or not the plugin button.               | 
| EnableIntegrationButtonDetails | bool                   | false         | Parameters to display or not more infos in the plugin button. | 
| EnableIntegrationChartTime     | bool                   | false         | Settings to display or not the chart with times session.      | 
| EnableIntegrationChartLog      | bool                   | false         | Settings to display or not the char with logs session.        | 

### Plugin data for game selected

| CustomOption                   | Type                   | Default       | Description                                                 |
| ------------------------------ | ---------------------- | ------------- | ----------------------------------------------------------- |
| HasData                        | bool                   | false         | Indicates if the game has data.                             | 
| HasDataLog                     | bool                   | false         | Indicates if the game has logs data.                        | 
| LastDateSession                | string                 | string.Empty  | The date of the last game session.                          |
| LastDateTimeSession            | string                 | string.Empty  | The date & time of the last game session.                   |
| LastPlaytimeSession            | string                 | string.Empty  | The playtime of the last game session.                      |
| AvgFpsAllSession               | int                    | 0             | Average FPS of all game session.                            |
| RecentActivity                 | string                 | string.Empty  | Recent activity (ex: "23.3 hours pas 2 weeks")              |

# Integration of plugin elements with [ContentControl](https://playnite.link/docs/devel/tutorials/extensions/customUiIntegration.html#theme-integration)

## Visibility 

### Visibility according to the presence of the plugin

```
<StackPanel Visibility="{PluginStatus Plugin=<PluginId>, Status=Installed}">
</StackPanel>
```

### Visibility depending the element visibility parameter in plugin settings

If the item is not enabled in the plugin settings, it is collapsed.

### Visibility according to the visibility of the element

```
<StackPanel Visibility="{Binding ElementName=<SourceName>_<ElementName>, Path=Visibility}">
</StackPanel>
```

## Plugin elements

### Button (supporting the different options in the plugin settings)
```
<ContentControl x:Name="GameActivity_PluginButton" />
```
![](https://i.imgur.com/oO4A1pO.png) ![](https://i.imgur.com/ndO7M2u.png)

### Chart with times session (supporting the different options in the plugin settings)
```
<ContentControl x:Name="GameActivity_PluginChartTime" />
```
Height is managed in plugin settings but you can defined a `MinHeight` and `MaxHeight`.
![](https://i.imgur.com/3NjknT1.png)

### Chart with times session (supporting the different options in the plugin settings)
```
<ContentControl x:Name="GameActivity_PluginChartLog" />
```
Height is managed in plugin settings but you can defined a `MinHeight` and `MaxHeight`.
![](https://i.imgur.com/rTFQjax.png)

## Custom elements with plugin data

### Button (example)
```
<Button Name="PART_CustomGameActivityButton">your custom template here</Button>
```