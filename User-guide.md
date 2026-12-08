# User guide

This page is the main entry point for everyday **GameActivity** usage.

## Start here

1. Play a game with GameActivity enabled so at least one session is recorded.
2. Open the GameActivity view (see [Open the GameActivity view](#open-the-gameactivity-view)) and inspect session details for that game.
3. Optionally configure a [hardware monitoring provider](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Hardware-monitoring-providers) (Afterburner, RTSS, LibreHardware, HWiNFO, or built-in Windows providers).
4. Use troubleshooting steps if sessions or sensor logs do not appear as expected.

## Open the GameActivity view

In **Settings → Extensions → GameActivity**, these toggles control where the plugin entry points appear:

| Setting                                              | Default | What it shows                                |
| ---------------------------------------------------- | ------- | -------------------------------------------- |
| Sidebar integration (`EnableIntegrationButtonSide`)  | On      | GameActivity item in the Playnite sidebar    |
| Top panel / header (`EnableIntegrationButtonHeader`) | Off     | GameActivity button in the top panel         |
| Game details button (`EnableIntegrationButton`)      | On      | Button inside game details (theme-dependent) |

You can also open activity data from the game menu when the plugin is installed. If the sidebar icon is missing, turn **sidebar integration** back on and restart or reload the Playnite UI.

<!-- SCREENSHOT: images/user-guide-open-view-sidebar.png | User guide — GameActivity sidebar entry -->

## Main pages for users

- [View details of a selected game session](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/View-details-of-a-selected-game-session) — Open per-session charts and metrics from the activity view.
- [Hardware monitoring providers](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Hardware-monitoring-providers) — Compare providers and pick Afterburner, RTSS, LibreHardware, HWiNFO, WMI, or Performance Counters.
- [How to use log with MSI Afterburner](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/How-to-use-log-with-MSI-Afterburner) — Capture FPS and hardware stats via Afterburner / RivaTuner.
- [How to use log with LibreHardwareMonitor Remote Web Server](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/How-to-use-log-with-LibreHardwareMonitor-Remote-Web-Server) — Point the plugin at a LibreHardwareMonitor remote endpoint.
- [How to use log with HWiNFO](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/How-to-use-log-with-HWiNFO) — Map HWiNFO shared-memory IDs or gadget indexes.
- [Troubleshooting](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Troubleshooting) — Fix common setup and logging issues quickly.

## Choose what to configure first

| Goal                                          | Start here                                                                                                                                                                                                |
| --------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Understand a single play session              | [View details of a selected game session](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/View-details-of-a-selected-game-session)                                                           |
| Choose which hardware provider to enable      | [Hardware monitoring providers](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Hardware-monitoring-providers)                                                                               |
| Log FPS / GPU / CPU with Afterburner          | [How to use log with MSI Afterburner](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/How-to-use-log-with-MSI-Afterburner)                                                                   |
| Stream sensors from LibreHardwareMonitor      | [How to use log with LibreHardwareMonitor Remote Web Server](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/How-to-use-log-with-LibreHardwareMonitor-Remote-Web-Server)                     |
| Map HWiNFO sensors                            | [How to use log with HWiNFO](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/How-to-use-log-with-HWiNFO)                                                                                     |
| Theme still hides charts or labels look wrong | [Theme modders guide](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Theme-modders-guide) + [Troubleshooting](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Troubleshooting) |

## Suggested quick validation

- Confirm a short play session appears in the GameActivity view for a known game.
- Open session details and check playtime / FPS averages when available.
- Only then enable a hardware provider and verify log charts for a new session.

<!-- SCREENSHOT: images/user-guide-session-overview.png | User guide — session list and details in the plugin view -->

## Related

- [Home](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki)
- [Theme modders guide](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Theme-modders-guide)
