# Addition in a custom theme (Playnite 8)

> **Legacy documentation.** This page describes the Playnite 8 fullscreen `Ga_*` DynamicResource model and old `PART_Ga*` / `PART_GameActivity_*` host names.
>
> For current Playnite 10 theme integration, use:
>
> - [Addition in a custom theme](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Addition-in-a-custom-theme)
> - [Theme chart keys](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Theme-chart-keys)
> - [Theme modders guide](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Theme-modders-guide)
>
> This page is kept only so existing wiki URLs and older themes still resolve.

In full screen application only the different resources below are available.

## Resources available with DynamicResource

| Name                           | Type   | Default      | Description                |
| ------------------------------ | ------ | ------------ | -------------------------- |
| `Ga_HasData`                   | bool   | false        | if have session data       |
| `Ga_HasDataLog`                | bool   | false        | if have log session data   |
| `Ga_LastDateSession`           | string | string.Empty | date last game session     |
| `Ga_LastDateTimeSession`       | string | string.Empty | datetime last game session |
| `Ga_LastPlaytimeSession`       | string | string.Empty | playtime last game session |
| `Ga_IntegrationShowGraphic`    | bool   | true         | value from settings        |
| `Ga_IntegrationShowGraphicLog` | bool   | true         | value from settings        |

## Code integration examples (Custom theme integration)

### Show an element if there is data

```xml
<StackPanel Tag="{DynamicResource Ga_HasData}">
    <StackPanel.Style>
        <Style>
            <Setter Property="Control.Visibility" Value="Visible" />
            <Style.Triggers>
                <DataTrigger Binding="{Binding RelativeSource={RelativeSource Self}, Path=Tag}" Value="False">
                    <Setter Property="Control.Visibility" Value="Collapsed" />
                </DataTrigger>
            </Style.Triggers>
        </Style>
    </StackPanel.Style>

    <!-- your custom code or a predefined extension element -->
</StackPanel>
```

### Show an element if the plugin is activated

```xml
<StackPanel Tag="{DynamicResource Ga_HasData}">
    <StackPanel.Style>
        <Style>
            <Setter Property="Control.Visibility" Value="Visible" />
            <Style.Triggers>
                <DataTrigger Binding="{Binding RelativeSource={RelativeSource Self}, Path=Tag}" Value="{x:Null}">
                    <Setter Property="Control.Visibility" Value="Collapsed" />
                </DataTrigger>
            </Style.Triggers>
        </Style>
    </StackPanel.Style>

    <!-- your custom code or a predefined extension element -->
</StackPanel>
```

### Show an element if there is data and the plugin is activated

```xml
<StackPanel Tag="{DynamicResource Ga_HasData}">
    <StackPanel.Style>
        <Style>
            <Setter Property="Control.Visibility" Value="Visible" />
            <Style.Triggers>
                <DataTrigger Binding="{Binding RelativeSource={RelativeSource Self}, Path=Tag}" Value="{x:Null}">
                    <Setter Property="Control.Visibility" Value="Collapsed" />
                </DataTrigger>
                <DataTrigger Binding="{Binding RelativeSource={RelativeSource Self}, Path=Tag}" Value="False">
                    <Setter Property="Control.Visibility" Value="Collapsed" />
                </DataTrigger>
            </Style.Triggers>
        </Style>
    </StackPanel.Style>

    <!-- your custom code or a predefined extension element -->
</StackPanel>
```

### Show a button that opens the plugin view

```xml
<StackPanel Name="PART_GaButtonWithJustIcon" Width="optional" Height="optional" />
```

```xml
<StackPanel Name="PART_GaButtonWithTitle" Width="optional" Height="optional" />
```

```xml
<StackPanel Name="PART_GaButtonWithTitleAndDetails" Width="optional" Height="optional" />
```

### Create a custom button that opens the plugin view

```xml
<Button Name="PART_GaCustomButton">your custom template here</Button>
```

### Show graphic with time session

```xml
<StackPanel Name="PART_GameActivity_Graphic" Width="optional" Height="optional" />
```

### Show graphic with last log session

```xml
<StackPanel Name="PART_GameActivity_GraphicLog" Width="optional" Height="optional" />
```
