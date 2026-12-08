# Troubleshooting

This page lists common problems and quick fixes for **GameActivity**.

## Quick navigation

- [Users](#users)
  - [Session details do not open or stay empty](#session-details-do-not-open-or-stay-empty)
  - [Playnite crashes after installing MSI Afterburner](#playnite-crashes-after-installing-msi-afterburner)
  - [Hardware log chart stays empty](#hardware-log-chart-stays-empty)
  - [LibreHardwareMonitor remote endpoint does not update](#librehardwaremonitor-remote-endpoint-does-not-update)
  - [HWiNFO logging is enabled but charts stay empty](#hwinfo-logging-is-enabled-but-charts-stay-empty)
  - [RivaTuner is enabled but FPS never appears](#rivatuner-is-enabled-but-fps-never-appears)
- [Theme Modders](#theme-modders)
  - [Nothing appears in my custom theme](#nothing-appears-in-my-custom-theme)
  - [Chart labels unreadable in fullscreen](#chart-labels-unreadable-in-fullscreen)
  - [Tooltip colours changed in every plugin](#tooltip-colours-changed-in-every-plugin)
- [Need more help](#need-more-help)

## Users

### Session details do not open or stay empty

#### Symptoms (Session details)

- Clicking a session row does nothing, or the detail pane has no metrics.
- The game has playtime in Playnite but GameActivity shows no sessions.

#### Likely causes (Session details)

- No GameActivity session was recorded for that game yet.
- The click target is not the session time / row that opens details.
- Filters hide the session in the current view.

#### Fix (Session details)

1. Play a short session with the plugin enabled, then reopen the GameActivity view.
2. Follow [View details of a selected game session](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/View-details-of-a-selected-game-session).
3. Clear filters and select the same game again.

### Playnite crashes after installing MSI Afterburner

#### Symptoms (Afterburner crash)

- Playnite fails to start or crashes after Afterburner / RTSS installation.

#### Likely causes (Afterburner crash)

- Known Playnite + RTSS injection conflict on startup.

#### Fix (Afterburner crash)

1. Check the Playnite wiki entry [Known Issues — Crash on startup](https://github.com/JosefNemec/Playnite/wiki/Known-Issues#crash-on-startup).
2. Complete the Afterburner setup only after Playnite starts cleanly — see [How to use log with MSI Afterburner](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/How-to-use-log-with-MSI-Afterburner).

### Hardware log chart stays empty

#### Symptoms (Empty hardware log)

- Session playtime exists, but the hardware / FPS log chart has no series.
- Plugin settings show a provider selected, yet metrics stay at zero.

#### Likely causes (Empty hardware log)

- Session logging (and the in-game alarm) are both off, so providers stay inactive.
- Afterburner graphs are not enabled for the required sensors.
- Afterburner / RivaTuner are not running during play.
- LibreHardwareMonitor remote URL / IP is wrong or the web server is stopped.
- HWiNFO IDs / gadget indexes are missing or HWiNFO is not running.
- A new session was not played after changing the provider.

#### Fix (Empty hardware log)

1. Confirm the provider overview matches what you enabled — [Hardware monitoring providers](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Hardware-monitoring-providers).
2. For Afterburner: verify Graph checkboxes and that RTSS is running — [MSI Afterburner guide](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/How-to-use-log-with-MSI-Afterburner).
3. For LibreHardwareMonitor: confirm the remote web server and the IP in plugin settings — [LibreHardwareMonitor guide](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/How-to-use-log-with-LibreHardwareMonitor-Remote-Web-Server).
4. For HWiNFO or RTSS-only setups, see the dedicated sections below.
5. Play a new session after saving settings, then reopen session details.

### LibreHardwareMonitor remote endpoint does not update

#### Symptoms (LHM remote)

- Plugin settings accept an IP, but sensor values never appear in logs.

#### Likely causes (LHM remote)

- Remote web server disabled in LibreHardwareMonitor.
- Firewall blocks the port, or the IP/port does not match the running host.
- Playnite and LHM are not on the same reachable network path.

#### Fix (LHM remote)

1. Enable the remote web server in LibreHardwareMonitor and note the bound address.
2. Enter the same host in GameActivity settings ([guide](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/How-to-use-log-with-LibreHardwareMonitor-Remote-Web-Server)).
3. Test the URL in a browser on the Playnite PC before starting a game.

### HWiNFO logging is enabled but charts stay empty

#### Symptoms (HWiNFO empty)

- HWiNFO shared memory or gadget mode is enabled in GameActivity, but session log charts stay empty.
- Playnite may warn that HWiNFO is enabled but the application is not running.

#### Likely causes (HWiNFO empty)

- HWiNFO is closed during play, or shared-memory / gadget reporting is disabled in HWiNFO.
- Shared memory: no sensor IDs filled for FPS / CPU / GPU / RAM (plugin treats HWiNFO as not configured).
- Gadget mode: all indexes left at `0`.
- Both HWiNFO modes enabled at once, or IDs / indexes copied from another PC layout.

#### Fix (HWiNFO empty)

1. Keep HWiNFO running for the whole session with the matching export mode enabled.
2. Enable **only one** HWiNFO mode and fill at least one metric — [How to use log with HWiNFO](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/How-to-use-log-with-HWiNFO).
3. Save settings, play a new session, then reopen session details.

### RivaTuner is enabled but FPS never appears

#### Symptoms (RivaTuner empty)

- **Use RivaTuner** is enabled, but FPS (and related framerate series) stay empty in the log chart.
- Other providers (WMI / Performance Counters) may still show CPU / RAM while FPS stays at zero.

#### Likely causes (RivaTuner empty)

- RivaTuner Statistics Server (RTSS) is not running during play.
- RTSS injection / hooks blocked for the game or for Playnite (see Afterburner crash notes).
- Only built-in Windows providers are sampling; no FPS source is actually active.

#### Fix (RivaTuner empty)

1. Start RTSS before launching the game (tray icon visible).
2. Prefer pairing RTSS with Afterburner when you also need GPU sensors — [MSI Afterburner guide](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/How-to-use-log-with-MSI-Afterburner) and [Hardware monitoring providers](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Hardware-monitoring-providers#rivatuner-rtss).
3. If Playnite itself crashes with RTSS installed, fix that first: [Playnite Known Issues — Crash on startup](https://github.com/JosefNemec/Playnite/wiki/Known-Issues#crash-on-startup).
4. Play a new session after RTSS is confirmed running.

## Theme Modders

### Nothing appears in my custom theme

#### Symptoms (Nothing appears in custom theme)

- Plugin controls are not visible in game details.
- `ContentControl` slots exist in XAML, but no UI is rendered.

#### Likely causes (Nothing appears in custom theme)

- Related integration toggles are disabled in plugin settings.
- `ContentControl` `x:Name` does not match the expected registration name.
- The selected game has no GameActivity data (`HasData` / `HasDataLog` false).

#### Fix (Nothing appears in custom theme)

1. Enable only the controls you use (`EnableIntegrationButton`, `EnableIntegrationChartTime`, `EnableIntegrationChartLog`).
2. Verify slot names exactly: `GameActivity_PluginButton`, `GameActivity_PluginChartTime`, `GameActivity_PluginChartLog` — see [Addition in a custom theme](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Addition-in-a-custom-theme).
3. Test on a game that already has sessions / log data.
4. Reload the theme view in Playnite.

### Chart labels unreadable in fullscreen

#### Symptoms (Chart labels fullscreen)

- Axis labels are too dark or too light on a fullscreen theme background.
- Default LiveCharts greys clash with the theme palette.

#### Likely causes (Chart labels fullscreen)

- No theme override for `GameActivityChartForegroundBrush` / `GameActivityChartSeparatorBrush`.
- Brushes were defined outside the `ContentControl` visual tree (not found by `TryFindResource`).

#### Fix (Chart labels fullscreen)

1. Put brush resources on the hosting `ContentControl` (or an ancestor) as shown in [Theme chart keys](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Theme-chart-keys).
2. Prefer per-control resources over application-wide overrides when only GameActivity charts should change.
3. Reload the theme and open a game that shows `GameActivity_PluginChartTime` or `GameActivity_PluginChartLog`.

### Tooltip colours changed in every plugin

#### Symptoms (Shared tooltips)

- Changing tooltip colours for GameActivity also restyles HowLongToBeat / other Lacro59 chart tooltips.

#### Likely causes (Shared tooltips)

- `CommonToolTip*` keys were overridden at application level; they live in shared `playnite-plugincommon` dictionaries.

#### Fix (Shared tooltips)

1. Prefer Playnite `PopupBackgroundColor` / `PopupBorderColor` / `TextColor` theme colours when possible.
2. If you must override `CommonToolTip*`, accept the multi-plugin impact — details in [Theme chart keys](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Theme-chart-keys).

## Need more help

- [User guide](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/User-guide)
- [Hardware monitoring providers](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Hardware-monitoring-providers)
- [Theme modders guide](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Theme-modders-guide)
- [Home](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki)
- [GitHub issues](https://github.com/Lacro59/playnite-gameactivity-plugin/issues)
