# Resident Evil: Revelations (Nintendo 3DS) — Native Android ARM64 Vulkan Port

A native **Android ARM64 (arm64-v8a)** port of **Resident Evil: Revelations (Nintendo 3DS, USA `CTR-P-ABRE`)** powered by Ahead-Of-Time (**AOT**) ARM11 static recompilation (`3dsrecomp`) and a hardware **Vulkan 1.3** PICA200 renderer (`zakuro`).

> **Note:** This public repository hosts **pre-built APK releases and documentation only**. No copyrighted Nintendo or Capcom game assets are distributed here — you must supply your own decrypted `.3ds` / `.cci` ROM copy.

---

## Features

- **AOT ARM11 -> ARM64 Static Recompilation (`3dsrecomp`)**
  - **50,564 functions** (**97.3% static coverage**, 2.18M ARM11/Thumb instructions) statically compiled to native **ARM64** code (`librecomp.a`) linked directly inside `libzakuro_rerev.so`.
  - Zero CRO dynamic module overhead (`0` CRO modules in RE: Revelations — 100% of executable code lives in ExeFS `.code`).
- **Hardware Vulkan 1.3 PICA200 Renderer (`zakuro-gpu`)**
  - Zero-copy shared Vulkan device presentation directly from GPU framebuffers.
  - **1x – 4x Internal Resolution Scaling** (up to `1600x960` top screen).
  - Native GPU vertex shader SPIR-V translation (`naga`) + persistent on-device Vulkan pipeline cache.
  - **60 FPS Frame Interpolation** — smoothly interpolates 30 FPS gameplay to 60 Hz without altering game logic or physics speed.
  - **Widescreen Top Screen (16:9)** & **Screen Filters** (`Smooth` / `Sharp` / `Pixels`).
  - **Citra HD Texture Pack** support (`Android/data/com.rerev.port/files/zakuro_data/mods/0004000000060200/textures/`).
- **Mobile-First Dual-Screen & Circle Pad Pro Controls**
  - Native **New 3DS / Circle Pad Pro** emulation (`ZL / ZR` + `C-Stick`).
  - **Right-Screen Touch-Swipe Camera & Aiming** mapped smoothly to the C-Stick.
  - **Direct 3DS Bottom Touch Screen** pass-through — tap Inventory, Weapon Swap, Map, Genesis Scanner, and keypads directly with your finger.
  - **1-Tap `[SCR]` Layout Switcher**: cycle between `Large Top`, `Top Only`, `Bottom Only`, `Side by Side`, and `Stacked`.
  - Adjustable Touch Opacity (`< >`), Swipe Sensitivity, **Save States (Slots 1–3)**, Fast-Forward (`[FF]`), and full **Bluetooth / USB Gamepad** support.
  - **32728 Hz Stereo DSP Audio** via low-latency Android `AudioTrack`.

---

## Requirements

- **OS:** Android 10+ (API 29+), **ARM64 (`arm64-v8a`)**
- **GPU:** Vulkan 1.3 capable mobile GPU (e.g. **Mali-G57 / Valhall**, **Adreno 6xx / 7xx**, **Xclipse**)
- **ROM:** Your own decrypted USA dump of *Resident Evil: Revelations* (`.3ds` or `.cci`, TitleID `0004000000060200`)

---

## Installation & Setup

1. Download the latest APK from the [**Releases**](https://github.com/luhaouyu/ResidentEvilRevelations-Port/releases) page and install it.
2. Place your decrypted `.3ds` / `.cci` ROM in:
   ```text
   /storage/emulated/0/Rerev/
   ```
3. Launch **RE: Revelations**, allow storage access when prompted, and play!

### In-Game HUD & Controls
| Button / Gesture | Action |
|---|---|
| Left Analog Stick | Move (3DS Circle Pad) |
| Drag open top screen | Look / Aim (Circle Pad Pro C-Stick) |
| Tap Bottom Screen | Direct 3DS Touch Screen (Inventory, Map, Weapons, Scanner) |
| `L / R / ZL / ZR` | Aim / Shoot / Reload / Knife |
| `[SCR]` (top-right) | 1-tap Screen Layout toggle (`Large Top` / `Top Only` / `Bottom Only` / `Side by Side`) |
| `[FF]` (top-right) | Toggle Fast-Forward |
| `[SET]` (top-right) | Settings, Resolution, 60 FPS Interp, Opacity, Save States, Engine Log |

---

## Credits & Upstream Technology
- Built on [**fearkov/3dsrecomp**](https://github.com/fearkov/3dsrecomp) (MIT) and [**fearkov/zakuro**](https://github.com/fearkov/zakuro) (MIT).
- *Resident Evil: Revelations* is a trademark of Capcom Co., Ltd. Nintendo 3DS is a trademark of Nintendo Co., Ltd.
