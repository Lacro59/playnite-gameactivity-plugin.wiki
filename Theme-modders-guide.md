# Theme modders guide

This page is the main entry point for integrating **GameActivity** into custom Playnite themes.

## Start here

1. Add plugin controls with correct `ContentControl` names.
2. Enable the matching `EnableIntegration...` toggles in plugin settings.
3. Optionally override chart brushes for desktop or fullscreen themes.
4. Add localization and icon font resources if your theme uses them.
5. Use troubleshooting if controls or bindings are not visible.

## Main pages for modders

- [Addition in a custom theme](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Addition-in-a-custom-theme) — Identifiers, controls, bindings, and examples.
- [Theme chart keys](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Theme-chart-keys) — Chart chrome, hardware-log series, and shared tooltip keys.
- [Use localization string in a custom theme](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Use-localization-string-in-a-custom-theme) — Merge localization resources and use plugin keys.
- [Use font in a custom theme](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Use-font-in-a-custom-theme) — Load icon font and use Unicode glyphs.
- [Troubleshooting](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Troubleshooting) — Fix common integration and binding problems.

## Suggested integration sequence

- Enable only the display toggles you need (`EnableIntegrationButton`, `EnableIntegrationChartTime`, `EnableIntegrationChartLog`).
- Validate one control first (usually the button or the time chart).
- Add chart brush overrides after the baseline control renders.
- See a full example theme: [playnite-defaultextend-theme](https://github.com/Lacro59/playnite-defaultextend-theme).

<!-- SCREENSHOT: images/theme-modders-guide-integration-overview.png | Theme modders guide — ContentControl slots in a custom theme -->

## Related

- [Home](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki)
- [User guide](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/User-guide)
