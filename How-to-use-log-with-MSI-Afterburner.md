# How to use log with MSI Afterburner

Use [MSI Afterburner](https://www.msi.com/Landing/afterburner) with RivaTuner Statistics Server (RTSS) so GameActivity can record FPS and hardware sensors during play.

Quick links:

- [Home](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki)
- [User guide](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/User-guide)
- [Troubleshooting](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Troubleshooting)

## Before you start

If Playnite crashes after installing Afterburner / RTSS, fix that first: [Playnite Known Issues — Crash on startup](https://github.com/JosefNemec/Playnite/wiki/Known-Issues#crash-on-startup).

## Steps

1. Install [MSI Afterburner](https://www.msi.com/Landing/afterburner) (includes RivaTuner Statistics Server).

2. In Afterburner monitoring settings, enable **Graph** for at least:
   - Framerate
   - GPU temperature
   - GPU usage
   - CPU temperature

   <!-- SCREENSHOT: images/msi-afterburner-graph-checkboxes.png | MSI Afterburner — Graph enabled for framerate and hardware sensors -->

3. Start **MSI Afterburner** and **RivaTuner Statistics Server** before launching games.

   <!-- SCREENSHOT: images/msi-afterburner-rtss-running.png | System tray — Afterburner and RTSS running -->

4. In Playnite, open **Settings → Extensions → GameActivity** and select MSI Afterburner as the hardware log provider (and save).

   <!-- SCREENSHOT: images/msi-afterburner-plugin-settings.png | GameActivity settings — MSI Afterburner provider selected -->

5. Play a new session, then open [session details](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/View-details-of-a-selected-game-session) and confirm the hardware log chart has data.

## Validation checklist

- Afterburner and RTSS are running while the game is active.
- Graph checkboxes cover the sensors you expect in the chart.
- A **new** session was recorded after saving plugin settings.
- If the chart stays empty, see [Troubleshooting — Hardware log chart stays empty](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Troubleshooting#hardware-log-chart-stays-empty).

## Related

- [Hardware monitoring providers](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Hardware-monitoring-providers)
- [User guide](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/User-guide)
- [View details of a selected game session](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/View-details-of-a-selected-game-session)
- [How to use log with LibreHardwareMonitor Remote Web Server](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/How-to-use-log-with-LibreHardwareMonitor-Remote-Web-Server)
- [How to use log with HWiNFO](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/How-to-use-log-with-HWiNFO)
- [Troubleshooting](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Troubleshooting)
