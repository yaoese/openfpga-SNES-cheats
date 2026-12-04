# openfpga-SNES — Cheats mod / 金手指修改版

> **This is NOT the original core.** It is a modified version of
> [openfpga-SNES](https://github.com/agg23/openfpga-SNES) by **agg23 (Adam Gastineau)**, with MiSTer-style cheat code support added.
> All credit for the core itself goes to the original author(s) and the MiSTer project.
> I (yaoese) only added the cheat feature. Licensed under GPL-3.0, same as the original.
>
> **这不是原版核心。** 这是 **agg23 (Adam Gastineau)** 的 [openfpga-SNES](https://github.com/agg23/openfpga-SNES) 的修改版，只加了类似 MiSTer 的金手指功能。
> 核心本身的功劳全部属于原作者和 MiSTer 项目，我（yaoese）只是做了金手指的修改。协议与原版相同（GPL-3.0）。

## What was added / 新增内容

- Cheat codes in MiSTer `.gg` format, matched to each game by CRC by an offline PC tool.
  使用 MiSTer `.gg` 格式金手指，由离线 PC 工具按 CRC 自动匹配游戏。
- Per-game menu on the Pocket with a master switch and up to 14 per-cheat on/off switches.
  Pocket 上每个游戏一个菜单：一个总开关 + 最多 14 个逐条开关。
- Codes live in a block-RAM table (`cheat_lookup.sv`, a replacement for Kitrinx's `CODES`
  module that uses far less logic) and are fed by `cheat_manager.sv`.
  金手指表放在块 RAM 里（`cheat_lookup.sv`，替代 Kitrinx 的 `CODES` 模块，省大量逻辑），由 `cheat_manager.sv` 管理。
- The cheat file is a nonvolatile, read-only data slot (id 12, bridge address `0x50000000`)
  loaded from `Saves/snes/common/<game>.gg`. Master switch register `0x300`
  (bit0 on, bit1 use per-cheat switches), per-cheat switches `0x400`–`0x43C`.
  金手指文件是只读的 nonvolatile 数据槽（id 12，地址 `0x50000000`），从 `Saves/snes/common/<游戏名>.gg` 自动加载。
- The bundled `loader.bin` (chip32) is patched to also load the cheat slot. The PAL bitstream has no cheat support.
  内置的 `loader.bin` 已打补丁以加载金手指槽；PAL 版位流没有金手指。

The core is installed as a separate core (`agg23.SNESCheats`) and can live next to the original.
新核心名为 `agg23.SNESCheats`，可以和原版核心同时安装。

## Usage / 使用

Download the release zip, copy `Cores/` to the SD card, then run `sync_cheats.bat` from the
sync tool in [`tools/pocket-cheats`](tools/pocket-cheats) (the release zip includes it with the
cheat database, so it works fully offline)
with the SD card in your PC. Open the game on the Pocket and turn on **Cheats** in the menu.

下载 Release 里的 zip，把 `Cores/` 拷到 SD 卡；SD 卡插电脑运行同步工具 `sync_cheats.bat`（在 `tools/pocket-cheats` 里，Release 里的版本自带金手指库，完全离线）；
回到 Pocket 打开游戏，在菜单里打开 **Cheats** 总开关，再勾选想要的金手指。

## Credits / 致谢

- **agg23 (Adam Gastineau)** — original openFPGA core / 原版 openFPGA 核心
- **MiSTer project and core authors** — the emulation core this is based on / 移植来源
- **Kitrinx** — original MiSTer `CODES` cheat engine design / MiSTer 金手指模块原设计
- **MiSTer-devel/Cheats_MiSTer** and **GameHacking.org** contributors — cheat database / 金手指库
- yaoese — cheat mod only / 仅金手指修改

---

*Original README follows / 以下是原版 README：*

# SNES for Analogue Pocket

Ported from the original core developed by [srg320](https://github.com/srg320) ([Patreon](https://www.patreon.com/srg320)). Latest upstream available at https://github.com/MiSTer-devel/SNES_MiSTer.

Please report any issues encountered to this repo. Most likely any problems are a result of my port, not the original core. Issues will be upstreamed as necessary.

> [!WARNING]
> 
> Savestates/Memories/Sleep not supported
>
> Savestates/Memories/Sleep are not supported by any FPGA SNES core. Not this one, not the MiSTer core it's ported from, not the Analogue Super NT one.
> 
> **Support for savestates will _not_ be coming** to any of these cores. Do not ask. If you would like to learn more, see [issue #59](https://github.com/agg23/openfpga-SNES/issues/59) and [this discussion on the MiSTer forums](https://misterfpga.org/viewtopic.php?t=4944).

## Installation

### Easy mode

I highly recommend the updater tools by [@mattpannella](https://github.com/mattpannella) and [@RetroDriven](https://github.com/RetroDriven). If you're running Windows, use [the RetroDriven GUI](https://github.com/RetroDriven/Pocket_Updater), or if you prefer the CLI, use [the mattpannella tool](https://github.com/mattpannella/pocket_core_autoupdate_net). Either of these will allow you to automatically download and install openFPGA cores onto your Analogue Pocket. Go donate to them if you can

### Manual mode
To install the core, copy the `Assets`, `Cores`, and `Platform` folders over to the root of your SD card. Please note that Finder on macOS automatically _replaces_ folders, rather than merging them like Windows does, so you have to manually merge the folders.

## Usage

ROMs should be placed in `/Assets/snes/common`. Both headered and unheadered ROMs are now supported.

## Features

### Dock Support

Core supports four players/controllers via the Analogue Dock. To enable four player mode, turn on `Use Multitap` setting.

### Expansion Chips

All original expansion chips supported by MiSTer are also supported on the Pocket. The full list is:

* SA-1 (Super Mario RPG)
* Super FX/GSU-1/2 (Star Fox)
* DSP (Super Mario Kart)
* CX4 (Mega Man X 2)
* S-DD1 (Star Ocean)
* SPC7110 (Far East of Eden)
* ST1010 (F1 Roc 2)
* BSX (Satellaview)

The Super Game Boy, ST011 (Hayazashi Nidan Morita Shougi), and ST018 (Hayazashi Nidan Morita Shougi 2) are not supported in the MiSTer core, and therefore are not supported here. Additionally, the homebrew MSU expansion chip is not currently supported.

#### BSX

BSX ROMs must be patched to run without BIOS. The BSX BIOS is not currently supported

### Savestates/Memories/Sleep

> **Warning**: Not supported

Savestates/Memories/Sleep are not supported by any FPGA SNES core. Not this one, not the MiSTer core it's ported from, not the Analogue Super NT one.

**Support for savestates will _not_ be coming** to any of these cores. Do not ask. If you would like to learn more, see [issue #59](https://github.com/agg23/openfpga-SNES/issues/59) and [this discussion on the MiSTer forums](https://misterfpga.org/viewtopic.php?t=4944).

### Video

* `Square Pixels` - The internal resolution of the SNES is a 8:7 pixel aspect ratio (wide pixels), which roughly corresponds to what users would see on 4:3 display aspect ratio CRTs. Some games are designed to be displayed at 8:7 PAR (the core's default), and others at 1:1 PAR (square pixels). The `Square Pixels` option is provided to switch to a 1:1 pixel aspect ratio
* `Pseudo Transparency` - Enable blending of adjacent pixels, used in some games to simulate transparency

### Turbo

* `CPU Turbo` - Applies a speed increase to the main SNES CPU. **NOTE:** This has different compatibility with different games. See the [MiSTer list of games](https://github.com/MiSTer-devel/SNES_MiSTer/blob/master/SNES_Turbo.md) that this feature works with
* `SuperFX Turbo` - Applies a speed increase to the GSU (SuperFX) chip. Can be used in addition to the `CPU Turbo` option in games like Star Fox to maintain a higher frame rate.

### Controller Options

There are several options provided for selecting which type of controller the core will emulate.

* `Gamepad` - The standard SNES controller used with most games.
* `Super Scope` - The Super Scope lightgun that's used with most lightgun games. See Lightguns for more details.
* `Justifier` - The Justifier lightgun that's used with Lethal Enforcers. See Lightguns for more details.
* `Mouse` - The SNES mouse that's used with Mario Paint and several other games. See SNES Mouse for more details.

### Lightguns

Core supports virtual lightguns by selecting the `Super Scope` or `Justifier` options under `Controller Options`. Most lightgun games user the Super Scope but Lethal Enforcers uses the Justifier. The crosshair can be controlled with the D-Pad or left joystick, using the A button to fire and the B button to reload. D-Pad aim sensitivity can be adjusted with the `D-Pad Aim Speed` setting.

**NOTE:** Joystick support for aiming only appears to work when a controller is paired over Bluetooth and not connected to the Analogue Dock directly by USB.

### SNES Mouse

Core supports a virtual SNES mouse by selecting `Mouse` under `Controller Options`. The mouse can be moved with the D-Pad or left joystick and left and right clicks can be performed by pressing the A and B buttons respectively. Mouse D-Pad movement sensitivity can be adjusted with the `D-Pad Aim Speed` setting.

**NOTE:** The dock firmware doesn't currently support a USB mouse.