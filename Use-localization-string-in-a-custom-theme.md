# Use localization string in a custom theme

Use this guide to load and preview plugin localization keys in your custom theme.

Quick links:

- [Home](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki)
- [Addition in a custom theme](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Addition-in-a-custom-theme)
- [Troubleshooting](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Troubleshooting)

## Prerequisites

- A custom Playnite theme project.
- Access to plugin `LocSource.xaml`.
- Theme resources configured to merge external dictionaries.

## Setup

1. Locate and copy plugin `LocSource.xaml`.
2. Add or merge it into your theme resources (Blend or XAML dictionaries).
3. Reference localization keys via `DynamicResource`.

<!-- SCREENSHOT: images/theme-locsource-merged.png | Theme — LocSource.xaml merged -->

## Example usage

GameActivity keys use the `LOCGameActivity…` prefix. Example:

```xml
<TextBlock Text="{DynamicResource LOCGameActivityTitle}" Style="{DynamicResource BaseTextBlockStyle}" />
```

<!-- SCREENSHOT: images/theme-localization-label.png | Theme — resolved GameActivity localization label -->

## Runtime fallback when plugin keys are missing

If the plugin is not installed (or resources are missing), localization keys may resolve to empty text.

Use a string-to-visibility converter to hide empty labels:

```xml
<TextBlock Text="{DynamicResource LOCGameActivityTitle}"
           Margin="0,15,0,5"
           Style="{DynamicResource BaseTextBlockStyle}"
           Visibility="{Binding RelativeSource={RelativeSource Self}, Path=Text, Converter={converters:StringNullOrEmptyToVisibilityConverter}}" />
```

## Common errors

| Symptom                                      | Likely cause                       | Fix                                                     |
| -------------------------------------------- | ---------------------------------- | ------------------------------------------------------- |
| `DynamicResource LOCGameActivity…` is empty  | `LocSource.xaml` not merged        | Merge `LocSource.xaml` into active runtime dictionaries |
| Key works in editor but not in Playnite      | Resource dictionary scope mismatch | Ensure merge is done in dictionaries loaded at runtime  |
| Layout shows blank gaps                      | Missing fallback visibility        | Use string-to-visibility converter for plugin labels    |
| Wrong plugin text (other LOC prefixes)       | Copied another plugin LocSource    | Use GameActivity `LOCGameActivity…` keys only           |

---

> [!WARNING]
> Localization keys are embedded into the final theme by the Playnite toolbox, but this does not affect performance.
