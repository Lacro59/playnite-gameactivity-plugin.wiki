# View details of a selected game session

In the GameActivity extension view, you can open metrics for one recorded play session (playtime, averages, and hardware log charts when available).

Quick links:

- [Home](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki)
- [User guide](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/User-guide)
- [Troubleshooting](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Troubleshooting)

## Prerequisites

- GameActivity is installed and enabled.
- At least one play session was recorded for the game you want to inspect.
- You can open the GameActivity plugin view:
  - **Sidebar** — enable sidebar integration in plugin settings (`EnableIntegrationButtonSide`, on by default).
  - **Top panel** — enable the header button (`EnableIntegrationButtonHeader`, off by default).
  - **Game details / game menu** — when the details button or menu entry is available.

See [User guide — Open the GameActivity view](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/User-guide#open-the-gameactivity-view).

## Steps

1. Open the GameActivity view (sidebar, top panel, or game menu) and select the game.
2. Locate the session row (date / playtime) you want to inspect.
3. Click the session time (or the session row that opens details) to show the detail pane.
4. Review session metrics and, if a hardware provider was active, the log chart for that session.

<!-- SCREENSHOT: images/view-details-session-list.png | Session list — click a playtime row to open details -->

<!-- SCREENSHOT: images/view-details-session-metrics.png | Session details — metrics and charts for the selected session -->

## What you should see

| Area           | Typical content                                        |
| -------------- | ------------------------------------------------------ |
| Session list   | Date, duration, source / platform when available       |
| Detail metrics | Playtime, averages (for example FPS) when recorded     |
| Log chart      | CPU / GPU / RAM / FPS series if a provider logged data |

If the list is empty, play a short session first, then reopen the view — see [Troubleshooting — Session details](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Troubleshooting#session-details-do-not-open-or-stay-empty).

## Related

- [User guide](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/User-guide)
- [Hardware monitoring providers](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Hardware-monitoring-providers)
- [How to use log with MSI Afterburner](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/How-to-use-log-with-MSI-Afterburner)
- [How to use log with LibreHardwareMonitor Remote Web Server](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/How-to-use-log-with-LibreHardwareMonitor-Remote-Web-Server)
- [How to use log with HWiNFO](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/How-to-use-log-with-HWiNFO)
- [Troubleshooting](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Troubleshooting)
