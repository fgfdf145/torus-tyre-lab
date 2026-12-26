# Torus Tyre Lab

[Download](../../releases)

![Torus Tyre Lab](images/overview.png)

A live test rig for one tyre. Set its load, speed, slip angle, slip ratio, camber, pressure and road, and watch it deform, touch the road, make its forces, warm up and wear. No game and no car. The tyre is a flexible ring model.

## What it shows

**The tyre in 3D**, as it is deformed at that moment, lit and solid or as the model's parts. Colour it by temperature, grip or wear, magnify the deformation, slow it down or step it 1 ms at a time.

**Roads**: flat, cleats, waves, a random road by ISO 8608 with stones, potholes and cracks, natural ground, or a mix of them all.

![A tyre on a random road, with stones, a pothole and cracks](images/road.png)

![A tyre on natural ground](images/ground.png)

**Racetrack kerbs**: the FIA's five types, from the Vallelunga of 50 or 100 mm to the double negative, or one of your own.

![A tyre on a Vallelunga kerb](images/kerb.png)

**A suspension**, where you want one: the wheel on a spring and a damper under a quarter of a car. It hops, leaves the road and lands.

![A wheel on its suspension, rolling over cleats](images/suspension.png)

**The contact patch**: pressure, shear and sliding, block by block.

![The contact patch, and the load across the tread](images/contact.png)

**Forces, heat and wear**: side force, aligning moment and force along the wheel as curves and over time; temperatures from the tread's skin to the gas; and maps of the whole tread. Curves can be pinned as a reference beside the next ones.

## Requirements

| | Windows | Mac |
| --- | --- | --- |
| System | 64-bit Windows 10 or 11 (tried on Windows 11 alone so far) | macOS 11 or later (tried on macOS 27 alone so far) |
| Processor | Intel or AMD with AVX2 | Apple silicon (M series) |
| Graphics | Direct3D 12, or Vulkan 1.3 | any |
| Newest package | 0.3.2 | 0.2.0-beta.1 |

The pictures here are of the Windows version. The Mac's package is older: no solid 3D view, suspension or Settings menu yet. [CHANGELOG.md](https://github.com/fgfdf145/torus-tyre-lab/blob/main/CHANGELOG.md) has what is new.

## Install

**Windows**

1. Download `Torus-Tyre-Lab-…-windows-x64.zip` from [Releases](../../releases) and unpack it.
2. Open `torus_tyre_lab.exe`. There is nothing to install.
3. The program is not signed, so Windows may stop it the first time. Click **More info**, then **Run anyway**.

**Mac**

1. Download `Torus-Tyre-Lab-…-mac-arm64.zip` from [Releases](../../releases) and unpack it.
2. Drag **Torus Tyre Lab** into Applications.
3. macOS stops it the first time, as it is not notarised by Apple. Click Done, then go to **System Settings > Privacy & Security** and click **Open Anyway** further down.

## Use

- The conditions are on the left, the plots on the right. Panels can be moved, docked and closed.
- With a mouse, drag a plot to move it, turn the wheel to zoom and double-click to reset it. On a Mac's trackpad, two fingers move it and a pinch zooms. The **Controls** menu lists every one, the 3D tyre's too.
- **Settings** has the language (English, Chinese or Japanese), the units, the graphics and the 3D view's draw distance.
- `F11` fills the screen with the window, and **Full screen** in the 3D view with the tyre alone. `Esc` comes back.
- **Open...**, or a file dropped on the window, opens tyre data (`.ringtyre`) or a Magic Formula file (`.tir`). On a Mac, `Command+O` does too.
- An example tyre is in the zip: `Torus road tyre.ringtyre`.

## Command line

`torus_tyre_run`, in the zip, rolls a tyre without a window and writes CSV. Open a terminal in the unpacked folder.

On Windows:

```powershell
.\torus_tyre_run.exe run --load 3000,5000 --slip-angle 0:8:2 --speed 120 --summary
```

On a Mac, first lift macOS's block on that folder, once:

```bash
xattr -dr com.apple.quarantine .
```

```bash
./torus_tyre_run run --load 3000,5000 --slip-angle 0:8:2 --speed 120 --summary
```

`--help` lists every option.

## For an AI (MCP)

`tyre_mcp.py` is an MCP server: an AI can roll tyres, work out force curves, and read and change tyre data with it. It needs Python 3.9 or later and has to stay in the same folder as `torus_tyre_run`. In a program that takes MCP servers:

```json
{ "mcpServers": { "torus-tyre": { "command": "python3", "args": ["/the/unpacked/folder/tyre_mcp.py"] } } }
```

On Windows the command is `python`, and the path is written with forward slashes: `C:/the/unpacked/folder/tyre_mcp.py`.

## Terms

Free of charge for any use that is not commercial. Do not sell it or share its files anywhere but here. This repository has the packages alone; it is not open source. [LICENSE.txt](LICENSE.txt) is what counts. The open-source software in it is listed in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
