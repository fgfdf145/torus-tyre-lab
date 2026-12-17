# Torus Tyre Lab

[中文](#中文) · [English](#english) · [Download](../../releases)

![Torus Tyre Lab](images/overview.png)

## 中文

一条轮胎的实时试验台。设定载荷、车速、侧偏角、滑移率、外倾角、胎压和路面，就能看到轮胎怎么变形、接地、产生力、升温和磨损。不需要游戏，也不需要车。轮胎用的是柔性环模型。

**系统要求：** Apple 芯片（M 系列）的 Mac，macOS 11 或更高版本。目前只在 macOS 27 上试过。Windows 版以后再加。

### 安装

1. 在 [Releases](../../releases) 下载 `Torus-Tyre-Lab-…-mac-arm64.zip`，双击解压。
2. 把 **Torus Tyre Lab** 拖进“应用程序”。
3. 第一次打开会被 macOS 拦下，因为它没有经过苹果公证。点“完成”，再到 **系统设置 > 隐私与安全性**，在页面下方点 **仍要打开**。

### 使用

- 左侧调工况，右侧是图表，面板可以拖动、停靠和关闭。
- 图表用双指移动、捏合缩放、双击复位。3D 轮胎用双指旋转。全部手势在菜单 **Controls** 里。
- `Command+O` 或直接把文件拖进窗口，可以打开 `.ringtyre` 轮胎数据，或带 Magic Formula 的 `.tir` 文件。
- 压缩包里有一条示例轮胎 `Torus road tyre.ringtyre`。

### 命令行

压缩包里的 `torus_tyre_run` 不开窗口就能跑工况，结果是 CSV。在解压出来的文件夹里打开终端，第一次先解除系统对这个文件夹的拦截：

```bash
xattr -dr com.apple.quarantine .
```

```bash
./torus_tyre_run run --load 3000,5000 --slip-angle 0:8:2 --speed 120 --summary
```

全部选项见 `./torus_tyre_run --help`。

### 给 AI 用（MCP）

`tyre_mcp.py` 是 MCP 服务，AI 可以用它跑工况、算力曲线、读改轮胎数据。需要 Python 3.9 或更高版本，并且要和 `torus_tyre_run` 放在同一个文件夹。在支持 MCP 的程序里这样登记：

```json
{ "mcpServers": { "torus-tyre": { "command": "python3", "args": ["/解压后的文件夹/tyre_mcp.py"] } } }
```

### 使用条款

免费，可用于任何非商业用途；不得出售，也不得在这里以外的地方分享它的文件。这里只发布安装包，不是开源项目。以 [LICENSE.txt](LICENSE.txt) 为准。它包含的开源软件见 [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)。

## English

A live test rig for one tyre. Set its load, speed, slip angle, slip ratio, camber, pressure and road, and watch it deform, touch the road, make its forces, warm up and wear. No game and no car. The tyre is a flexible ring model.

**Needs** a Mac with Apple silicon (M series) and macOS 11 or later. It has only been tried on macOS 27 so far. Windows will follow.

### Install

1. Download `Torus-Tyre-Lab-…-mac-arm64.zip` from [Releases](../../releases) and unpack it.
2. Drag **Torus Tyre Lab** into Applications.
3. macOS stops it the first time, as it is not notarised by Apple. Click Done, then go to **System Settings > Privacy & Security** and click **Open Anyway** further down.

### Use

- The conditions are on the left, the plots on the right. Panels can be moved, docked and closed.
- On a plot, two fingers move it, a pinch zooms, a double click resets it. Over the 3D tyre two fingers turn it. The **Controls** menu lists every gesture.
- `Command+O`, or a file dropped on the window, opens tyre data (`.ringtyre`) or a Magic Formula file (`.tir`).
- An example tyre is in the zip: `Torus road tyre.ringtyre`.

### Command line

`torus_tyre_run`, in the zip, rolls a tyre without a window and writes CSV. Open a terminal in the unpacked folder. The first time, lift macOS's block on that folder:

```bash
xattr -dr com.apple.quarantine .
```

```bash
./torus_tyre_run run --load 3000,5000 --slip-angle 0:8:2 --speed 120 --summary
```

`./torus_tyre_run --help` lists every option.

### For an AI (MCP)

`tyre_mcp.py` is an MCP server: an AI can roll tyres, work out force curves, and read and change tyre data with it. It needs Python 3.9 or later and has to stay in the same folder as `torus_tyre_run`. In a program that takes MCP servers:

```json
{ "mcpServers": { "torus-tyre": { "command": "python3", "args": ["/the/unpacked/folder/tyre_mcp.py"] } } }
```

### Terms

Free of charge for any use that is not commercial. Do not sell it or share its files anywhere but here. This repository has the packages alone; it is not open source. [LICENSE.txt](LICENSE.txt) is what counts. The open-source software in it is listed in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
