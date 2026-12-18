# Graphic Analysis

A clean, full-height [Rainmeter](https://www.rainmeter.net/) skin for Windows that shows live system performance graphs right on your desktop.

![Graphic Analysis screenshot](screenshot.png)

## Features

- **CPU** usage graph with 0 / 50 / 100 scale and live percentage
- **GPU** usage graph plus dedicated **VRAM** in use
- **RAM** usage graph with used / total memory
- **Disk C:** usage bar with used / total space
- **Temperature** graph of the CPU in °C, turning green / yellow / red as it heats up (needs [HWiNFO](https://www.hwinfo.com/))
- **Network** download and upload graph with live speed
- System **uptime**
- Auto-fits your screen height (taskbar-aware) in a slim 240px column
- Easy to customize: colors and width live in one place

## Installation (CMD)

Run one line at a time:

```
winget install --id Rainmeter.Rainmeter -e
cd /d "%USERPROFILE%\Documents\Rainmeter\Skins"
git clone https://github.com/RadicalMike/graphic-analysis-rainmeter.git MikeDevMonitor
start "" "C:\Program Files\Rainmeter\Rainmeter.exe"
"C:\Program Files\Rainmeter\Rainmeter.exe" !ActivateConfig MikeDevMonitor MikeDevMonitor.ini
```

Wait a few seconds after starting Rainmeter before activating the skin.

**Tip:** right-click the skin > Settings > Position > On desktop, so it stays behind your windows like a widget.

## Temperature (HWiNFO)

Rainmeter can't read hardware sensors by itself, so the temperature comes from the free version of HWiNFO through the Windows registry (no plugin needed).

1. Install it: `winget install --id REALiX.HWiNFO -e`
2. Open HWiNFO in **Sensors-only** mode.
3. Sensor settings > **HWiNFO Gadget** tab > check **Enable reporting to Gadget**.
4. Select the CPU package temperature (**CPU Package**, or **CPU Inteira** in Portuguese) and check **Report value in Gadget**. Its **Index** must match `IdxTempCPU` in the skin (default `0`).
5. Main settings > check **Auto Start**, **Show Sensors on Startup**, **Minimize Sensors on Startup** and **Minimize Sensors instead of closing**, so it keeps reporting in the background.

Check that HWiNFO is reporting:

```
reg query HKCU\Software\HWiNFO64\VSB
```

If the key is missing while HWiNFO is open, uncheck and re-check **Enable reporting to Gadget**.

## Customization

Edit the `[Variables]` section of `MikeDevMonitor.ini`:

| Variable | What it does |
|---|---|
| `Wd` | Panel width in pixels (default `240`) |
| `CorCPU`, `CorGPU`, `CorRAM` | Graph colors (R,G,B) |
| `CorDisco` | Disk bar color |
| `CorDown`, `CorUp` | Network download / upload colors |
| `IdxTempCPU` | HWiNFO Gadget index of the CPU temperature (default `0`) |
| `CorFundo` | Background color and transparency (R,G,B,A) |

Then reload:

```
"C:\Program Files\Rainmeter\Rainmeter.exe" !Refresh MikeDevMonitor
```

## Notes

- GPU data comes from Windows performance counters through Rainmeter's UsageMonitor plugin.
- Integrated graphics have no dedicated memory, so VRAM may show `0 B`.
- Temperature shows `0°C` when HWiNFO is closed.
- On laptops without a battery, HWiNFO may freeze while detecting it. Disabling the leftover battery device fixes it (run as admin): `pnputil /disable-device "ACPI\PNP0C0A\1"` (check your ID with `pnputil /enum-devices /class Battery`).

## Author

Made by **MikeDev** - [@RadicalMike](https://github.com/RadicalMike)
