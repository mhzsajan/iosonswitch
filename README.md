# iosonswitch — iPadOS on Nintendo Switch, reworked & documented

Boot **iPadOS** natively on a Nintendo Switch. This repo is a
step-by-step rework of
**[brunostjohn/ios-on-switch-lmao](https://github.com/brunostjohn/ios-on-switch-lmao)**
by Bruno St John — with the installation guide rewritten as a
beginner-friendly walkthrough, hardware notes for **OLED / V2 / Lite**, and
an investigation into **removing the Mac + Switch-OLED-only restrictions**.

> **Credit:** all the engineering belongs to the upstream project
> (GPL-2.0). This repo only documents, reworks the steps, and tracks the
> porting work. Not affiliated with Nintendo or Apple.

## Status

| Item | State |
|---|---|
| Upstream version tracked | `ba7e0fb0` (2026-12-09) — [brunostjohn/ios-on-switch-lmao](https://github.com/brunostjohn/ios-on-switch-lmao) |
| Live upstream docs | <https://ios-on-switch.brunostjohn.com/> — newer than public `main` (says V1/V2/Lite beta, macOS/Windows/Linux installer; download links currently 404) |
| Switch OLED | ✅ Supported by upstream |
| Switch V2 (Mariko) | 🧪 Upstream live docs: “in beta” — see [docs/HARDWARE-MODELS.md](docs/HARDWARE-MODELS.md) |
| Switch Lite | 🧪 Upstream live docs: “in beta”, no TV output — see [docs/HARDWARE-MODELS.md](docs/HARDWARE-MODELS.md) |
| Building without a Mac | 🚧 Planned — cross-platform Rust installer exists only in upstream PR #2 (draft, no releases) — see [docs/MAC-FREE.md](docs/MAC-FREE.md) |
| Dock/TV (HDMI) output | 🧪 Kernel driver exists (`drivers/SwitchDisplayPort`), upstream live docs list it as **Beta** — see [docs/HDMI-OUTPUT.md](docs/HDMI-OUTPUT.md) |
| Prepped hardware | Switch OLED + V2 + Lite (modded), 128 GB SanDisk A1 microSD cards |

## Start here

- **Install guide (reworked, step by step):**
  [docs/INSTALL.md](docs/INSTALL.md)
- **Which Switch models / what needs porting:**
  [docs/HARDWARE-MODELS.md](docs/HARDWARE-MODELS.md)
- **Why it needs a Mac, and how to remove that:**
  [docs/MAC-FREE.md](docs/MAC-FREE.md)
- **Dock / HDMI output (TV) status & plan:**
  [docs/HDMI-OUTPUT.md](docs/HDMI-OUTPUT.md)
- **Upstream findings (PRs, CI, pinned inputs):**
  [docs/UPSTREAM-NOTES.md](docs/UPSTREAM-NOTES.md)

## What this project is

The Switch runs an NVIDIA Tegra X1+ (T210B01 “Mariko”) — the same chip in
the Switch V2, OLED and Lite. Upstream builds Apple's **XNU** kernel from
Apple's published source, adds ~40 IOKit drivers for Switch hardware, and
boots **iPadOS 26 / 27** on top, with arm64e code translated for the
Cortex-A57. It boots through **hekate** (U-Boot + ARM Trusted Firmware)
exactly like Linux/Android on Switch.

```
hekate → switchroot ATF + U-Boot → Q-HEN loader → XNU + Switch drivers → iPadOS
```

What works upstream: touchscreen (multi-touch, palm rejection), 1280×720
panel, rotation, brightness, power/volume buttons, Joy-Con (rails +
Bluetooth) and Pro Controller, Metal via metal2vulkan + Mesa NVK, hardware
H.264/HEVC/VP9 decode, HEIC/JPEG decode, H.264 encode, speakers/headphone
jack/Bluetooth audio, Wi-Fi + Bluetooth, USB-C to a computer, USB 2
accessories, battery/charging, sleep & wake, temperature sensors.

What does **not** work: Apple services (activation, Apple Account, iCloud,
App Store, FairPlay/DRM video), TV output through the dock, USB 3,
AirDrop, in-place updates (updating erases iOS data), and JavaScript JIT
(slow heavy websites).

## Hardware you need

| Thing | Notes |
|---|---|
| Switch **OLED** (now) — V2/Lite later | Must already boot **hekate** (modchip on OLED/V2/Lite) |
| microSD card | **32 GB+** partition for iOS; 128 GB SanDisk A1 is plenty |
| Computer | macOS with **Bazelisk** (~35 GB free) to build today; Linux/Windows support is the goal of [docs/MAC-FREE.md](docs/MAC-FREE.md) |
| Internet | The image builder downloads the iPadOS IPSW from Apple |

## Repo layout

```
README.md                   this file
docs/INSTALL.md             reworked step-by-step install guide
docs/HARDWARE-MODELS.md     OLED / V2 / Lite differences & code map
docs/MAC-FREE.md            Mac-only dependencies & Linux/CI porting plan
docs/HDMI-OUTPUT.md         dock/TV (DisplayPort) output status & plan
docs/UPSTREAM-NOTES.md      upstream PRs, CI, pins, credits
LICENSE                       MIT for this repo's docs; upstream is GPL-2.0
```

## Roadmap

- [x] Reworked install guide with checks at every step
- [x] Hardware/modeline audit of the upstream tree (OLED vs V2 vs Lite)
- [x] Mac-only dependency audit (Xcode pins, macOS APFS tools, Metal)
- [ ] First successful install on our OLED with a Mac (when MacBook arrives)
- [ ] Mac-free build route (GitHub Actions macOS runner first; Linux port later)
- [ ] V2 (Mariko) display/buttons support
- [ ] Switch Lite display/buttons support (no Joy-Con rails, smaller battery)
- [ ] Test dock/TV output on the existing `SwitchDisplayPort` driver, then on the broken-panel OLED via `--direct` + hekate autoboot

## Credits

- [brunostjohn/ios-on-switch-lmao](https://github.com/brunostjohn/ios-on-switch-lmao)
  — the original project (GPL-2.0)
- [UniXNU](https://github.com/UniXNU/UniXNU),
  [hekate](https://github.com/CTCaer/hekate),
  [switchroot](https://gitlab.com/switchroot),
  [HakiOS](https://github.com/oosexgang/hakios-xnu-kernel),
  [metal2vulkan](https://github.com/steelbrain/metal2vulkan),
  [Mesa NVK](https://docs.mesa3d.org/drivers/nvk.html) — see upstream README for the full list

Apple, iPadOS and the Apple logo are trademarks of Apple Inc. Nintendo Switch
is a trademark of Nintendo. This project claims no ownership of them.
