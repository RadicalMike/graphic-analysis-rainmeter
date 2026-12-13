# Graphic Analysis

A clean, full-height [Rainmeter](https://www.rainmeter.net/) skin for Windows that shows live system performance graphs right on your desktop.

![Graphic Analysis screenshot](screenshot.png)

## Features

- **CPU** usage graph with 0 / 50 / 100 scale and live percentage
- **GPU** usage graph plus dedicated **VRAM** in use
- **RAM** usage graph with used / total memory
- **Disk C:** usage bar with used / total space
- **Network** download and upload graph with live speed
- System **uptime**
- Auto-fits your screen height (taskbar-aware) in a slim 240px column
- Easy to customize: colors and width live in one place

## Installation (CMD)

Run one line at a time:

Wait a few seconds after starting Rainmeter before activating the skin.

**Tip:** right-click the skin > Settings > Position > On desktop, so it stays behind your windows like a widget.

## Customization

Edit the `[Variables]` section of `MikeDevMonitor.ini`:

| Variable | What it does |
|---|---|
| `Wd` | Panel width in pixels (default `240`) |
| `CorCPU`, `CorGPU`, `CorRAM` | Graph colors (R,G,B) |
| `CorDisco` | Disk bar color |
| `CorDown`, `CorUp` | Network download / upload colors |
| `CorFundo` | Background color and transparency (R,G,B,A) |

Then reload:

## Notes

- GPU data comes from Windows performance counters through Rainmeter's UsageMonitor plugin.
- Integrated graphics have no dedicated memory, so VRAM may show `0 B`.

## Author

Made by **MikeDev** - [@RadicalMike](https://github.com/RadicalMike)
