# Hardware monitoring providers

GameActivity can sample FPS and hardware sensors during play through several providers. Enable **session logging** (or the in-game alarm) first, then pick providers under **Settings → Extensions → GameActivity → Monitoring → Hardware monitoring providers**.

You can enable more than one provider. GameActivity aggregates available metrics; prefer a fast provider for FPS when possible.

Quick links:

- [Home](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki)
- [User guide](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/User-guide)
- [Troubleshooting](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Troubleshooting)

## Choose a provider

| Provider                     | Typical use                                                     | Relative cost              | Dedicated guide                                                                                                                                                                      |
| ---------------------------- | --------------------------------------------------------------- | -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| MSI Afterburner (MAHM)       | FPS + GPU/CPU sensors via Afterburner shared memory             | Fast                       | [How to use log with MSI Afterburner](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/How-to-use-log-with-MSI-Afterburner)                                              |
| RivaTuner (RTSS)             | FPS from RTSS shared memory (often paired with Afterburner)     | Fast                       | See [RivaTuner](#rivatuner-rtss) below                                                                                                                                               |
| LibreHardware Monitor        | Broad CPU / GPU / RAM sensors (local HTTP or remote web server) | Fast local / medium remote | [Remote web server](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/How-to-use-log-with-LibreHardwareMonitor-Remote-Web-Server) · [Local](#librehardware-monitor-local) |
| HWiNFO shared memory         | Precise sensors via sensor / element IDs                        | Medium                     | [How to use log with HWiNFO](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/How-to-use-log-with-HWiNFO)                                                                |
| HWiNFO gadget                | Same metrics via registry gadget indexes                        | Medium                     | [How to use log with HWiNFO](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/How-to-use-log-with-HWiNFO)                                                                |
| Windows Performance Counters | Built-in OS counters (no third-party app)                       | Medium                     | See [Built-in Windows providers](#built-in-windows-providers)                                                                                                                        |
| WMI                          | Built-in WMI queries (no third-party app)                       | Slow                       | See [Built-in Windows providers](#built-in-windows-providers)                                                                                                                        |

<!-- SCREENSHOT: images/hardware-providers-settings.png | GameActivity settings — Hardware monitoring providers section -->

## Quick recommendations

- Start with **MSI Afterburner** (and RTSS running) if you already use an OSD.
- Prefer **RivaTuner** when you mainly need FPS and already run RTSS.
- Use **LibreHardware Monitor** when you want rich sensors without Afterburner.
- Use **HWiNFO** when you already rely on HWiNFO and can map sensor IDs or gadget indexes.
- Keep **Performance Counters** / **WMI** as fallbacks when no external monitor is installed (WMI is the slowest).

## RivaTuner (RTSS)

1. Install and start [RivaTuner Statistics Server](https://www.guru3d.com/files-details/rtss-rivatuner-statistics-server-download.html) (also bundled with MSI Afterburner).
2. In GameActivity settings, enable **Use RivaTuner**.
3. Play a **new** session and check the hardware log chart in [session details](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/View-details-of-a-selected-game-session).

If Playnite crashes after installing RTSS, fix that first: [Playnite Known Issues — Crash on startup](https://github.com/JosefNemec/Playnite/wiki/Known-Issues#crash-on-startup).

## LibreHardware Monitor (local)

LibreHardware Monitor can expose sensors on the Playnite PC without a remote host.

1. Install [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) and keep it running.
2. In GameActivity settings, enable **Use LibreHardware Monitor**.
3. If a remote / IP field is shown, clear remote mode so the plugin talks to the local instance (leave the remote IP empty when not using remote).
4. Play a new session and verify the log chart.

For a remote host / LAN endpoint, use the dedicated guide: [How to use log with LibreHardwareMonitor Remote Web Server](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/How-to-use-log-with-LibreHardwareMonitor-Remote-Web-Server).

## Built-in Windows providers

### Performance Counters

1. In GameActivity settings, enable **Use Performance Counters** (on by default).
2. No extra application is required.
3. Play a new session and check whether CPU / GPU / RAM series appear.

Values depend on what Windows exposes for your hardware; FPS usually still needs RTSS, Afterburner, or HWiNFO.

### WMI

1. Enable **Use WMI** (on by default).
2. Expect higher read cost than other providers — useful as a fallback, not as the primary FPS source.
3. If charts feel sparse or slow, prefer Afterburner / RTSS / LibreHardware / HWiNFO for the metrics you care about.

## Validation checklist

- Session logging (or the in-game alarm) is enabled so providers are active.
- At least one provider matching the metrics you want is enabled and saved.
- External apps (Afterburner, RTSS, LibreHardwareMonitor, HWiNFO) stay running for the whole play session when used.
- A **new** session was recorded after changing providers.
- Empty charts → [Troubleshooting — Hardware log chart stays empty](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Troubleshooting#hardware-log-chart-stays-empty).

## Related

- [User guide](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/User-guide)
- [How to use log with MSI Afterburner](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/How-to-use-log-with-MSI-Afterburner)
- [How to use log with LibreHardwareMonitor Remote Web Server](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/How-to-use-log-with-LibreHardwareMonitor-Remote-Web-Server)
- [How to use log with HWiNFO](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/How-to-use-log-with-HWiNFO)
- [View details of a selected game session](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/View-details-of-a-selected-game-session)
- [Troubleshooting](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Troubleshooting)
