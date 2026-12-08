# How to use log with LibreHardwareMonitor Remote Web Server

[LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) can expose sensors through a local remote web server. GameActivity can poll that endpoint during play to fill the hardware log chart.

Quick links:

- [Home](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki)
- [User guide](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/User-guide)
- [Troubleshooting](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Troubleshooting)

## Prerequisites

- LibreHardwareMonitor installed and able to read your sensors.
- Remote web server enabled in LibreHardwareMonitor.
- Playnite PC can reach the host/port (same machine or LAN; firewall allowing the port).

## Steps

1. Open LibreHardwareMonitor and enable the **remote web server**.

2. Note the bound address (IP / hostname and port) shown by LibreHardwareMonitor.

   <!-- SCREENSHOT: images/lhm-remote-web-server.png | LibreHardwareMonitor — remote web server enabled with bind address -->

3. In Playnite, open **Settings → Extensions → GameActivity**, select LibreHardwareMonitor (remote) as the provider, and enter the same host/IP (and port if required).

   <!-- SCREENSHOT: images/lhm-plugin-settings-endpoint.png | GameActivity settings — LibreHardwareMonitor remote endpoint -->

4. Optional but recommended: open the remote URL in a browser on the Playnite PC and confirm JSON / sensor data loads.

5. Play a **new** session, then open [session details](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/View-details-of-a-selected-game-session) and check the hardware log chart.

## Validation checklist

- The remote web server stays running for the whole play session.
- The IP/host in plugin settings matches the LHM bind address.
- A browser on the Playnite PC can reach the endpoint.
- If values never appear, see [Troubleshooting — LibreHardwareMonitor remote](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Troubleshooting#librehardwaremonitor-remote-endpoint-does-not-update).

## Related

- [Hardware monitoring providers](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Hardware-monitoring-providers)
- [User guide](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/User-guide)
- [View details of a selected game session](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/View-details-of-a-selected-game-session)
- [How to use log with MSI Afterburner](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/How-to-use-log-with-MSI-Afterburner)
- [How to use log with HWiNFO](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/How-to-use-log-with-HWiNFO)
- [Troubleshooting](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Troubleshooting)
