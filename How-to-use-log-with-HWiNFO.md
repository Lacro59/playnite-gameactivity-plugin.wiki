# How to use log with HWiNFO

Use [HWiNFO](https://www.hwinfo.com/) so GameActivity can record FPS and hardware sensors during play. GameActivity supports two HWiNFO modes:

- **Shared memory** — map each metric with sensor ID + element ID (optional instance ID).
- **Gadget reporting** — map each metric with a registry gadget index.

Enable only one HWiNFO mode at a time.

Quick links:

- [Home](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki)
- [User guide](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/User-guide)
- [Hardware monitoring providers](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Hardware-monitoring-providers)
- [Troubleshooting](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Troubleshooting)

## Prerequisites

- HWiNFO installed and running while you play.
- Shared-memory or gadget reporting enabled in HWiNFO (depending on the mode you choose).
- GameActivity session logging (or the in-game alarm) enabled so providers are active.

## Shared memory mode

1. Start HWiNFO and enable **Shared Memory Support** (name may vary slightly by HWiNFO version).

2. Note the **sensor ID** and **element ID** for each metric you want (FPS, CPU / GPU load and temperature, RAM, optional 1% / 0.1% lows, power). Multi-GPU setups may also need an optional **instance ID**.

   <!-- SCREENSHOT: images/hwinfo-shared-memory-ids.png | HWiNFO — sensor and element IDs for shared memory -->

3. In Playnite, open **Settings → Extensions → GameActivity → Monitoring → Hardware monitoring providers**.

4. Enable **Use HWiNFO shared memory** and enter the IDs for the metrics you care about. Leave unused metrics empty.

   <!-- SCREENSHOT: images/hwinfo-plugin-shared-memory-settings.png | GameActivity settings — HWiNFO shared memory IDs -->

5. Save settings, play a **new** session, then open [session details](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/View-details-of-a-selected-game-session) and confirm the hardware log chart.

GameActivity treats shared memory as **not configured** until at least one of FPS, 1% low, 0.1% low, GPU, CPU, or RAM has a sensor ID filled in.

## Gadget mode

1. Start HWiNFO with **Gadget** / registry reporting enabled for the sensors you need.

2. Note the **registry index** for each metric (FPS, CPU, GPU, RAM, optional lows / power / temperatures).

   <!-- SCREENSHOT: images/hwinfo-gadget-indexes.png | HWiNFO — gadget registry indexes -->

3. In GameActivity settings, enable **Use HWiNFO gadget reporting** and set the indexes for the metrics you want (leave unused metrics at `0`).

   <!-- SCREENSHOT: images/hwinfo-plugin-gadget-settings.png | GameActivity settings — HWiNFO gadget indexes -->

4. Save, play a new session, and verify the log chart in session details.

Gadget mode is considered configured when at least one of FPS, 1% low, 0.1% low, GPU, CPU, or RAM has an index greater than `0`.

## Validation checklist

- HWiNFO stays running for the whole play session.
- Only one HWiNFO mode is enabled (shared memory **or** gadget).
- Shared memory: at least one sensor ID is filled; gadget: at least one index is greater than `0`.
- A **new** session was recorded after saving settings.
- If values never appear, see [Troubleshooting — HWiNFO](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Troubleshooting#hwinfo-logging-is-enabled-but-charts-stay-empty).

## Related

- [Hardware monitoring providers](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Hardware-monitoring-providers)
- [User guide](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/User-guide)
- [View details of a selected game session](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/View-details-of-a-selected-game-session)
- [How to use log with MSI Afterburner](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/How-to-use-log-with-MSI-Afterburner)
- [Troubleshooting](https://github.com/Lacro59/playnite-gameactivity-plugin/wiki/Troubleshooting)
