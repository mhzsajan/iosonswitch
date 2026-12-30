# Switch models — OLED (works) vs V2 & Lite (porting targets)

Upstream supports the **Switch OLED only** ("No other model is supported,
and none is planned"). We own a modded **OLED**, **V2** and **Lite**, each
with a genuine 128 GB SanDisk A1 microSD. This file maps the hardware
differences to the actual code so the ports have concrete starting points.

> Everything below was read from upstream commit `ba7e0fb0`. Line numbers
> are from that commit — verify with `grep` if upstream moved.

## What the three models share

| | OLED | V2 | Lite |
|---|---|---|---|
| SoC | NVIDIA Tegra X1+ (T210B01, Mariko) | **same** | **same** |
| CPU cores | 4× Cortex-A57 | **same** | **same** |
| GPU | Maxwell (GM20B-class) | **same** | **same** |
| RAM | 4 GB | **same** | **same** |
| Screen resolution | 1280×720 | 1280×720 | 1280×720 |
| hekate support | Yes | Yes | Yes |

Because the SoC is identical, **the XNU kernel, arm64e translation, GPU
(Mesa NVK + metal2vulkan), video engines and the ARM Trusted Firmware /
U-Boot boot path are shared**. The porting work is mostly *display, power
and input peripherals*.

## What differs (the hard parts)

### 1. Display / panel
| | OLED | V2 | Lite |
|---|---|---|---|
| Panel | 7.0″ Samsung **AMS699VC01** OLED | 6.2″ LCD | 5.5″ LCD |
| Backlight | none (OLED self-emissive) | LCD backlight (WLED) | LCD backlight (WLED) |
| Rotated portrait storage | Yes (720×1280 portrait, shown landscape) | Usually landscape-native (to confirm) | Usually landscape-native (to confirm) |
| Touch | Yes | Yes | Yes |

Code to look at:
- `drivers/NativeMobileDisplay/NativeLegacyDisplay.cpp:6860` —
  `panic("SwitchDisplay: %s: panel %#x has no cold init here (only the OLED's AMS699VC01, %#x)", ...)`.
  This is the hard OLED-only check that must gain panels for V2/Lite.
- `drivers/NativeMobileDisplay/TegraDisplayPower.cpp` — cold power-up /
  down: “the OLED has no LCD AVDD/WLED pins”, “Aula device takeover timeout”.
  LCD models need their AVDD and backlight pins driven.
- `drivers/NativeMobileDisplay/SwitchPortrait.h` —
  “The Switch OLED (Samsung AMS699VC01) is a portrait 720x1280 panel”.
- `drivers/NativeMobileDisplay/NativeScanout.h`,
  `drivers/NativeMobileDisplay/DisplayWindowProbe.h` (`kPanelWidth = 720,
  kPanelHeight = 1280`), `TegraDisplayColorSequence.h`.
- `boot/installer/ui.h` and `boot/handoff/display.h` assume 720×1280
  portrait / 1280×720 landscape.

### 2. Device tree / board identity
- `bazel/pinned/firmware/oled-sku3.dtb` — the pinned OLED (SKU 3) DTB.
  V2 and Lite need their own DTBs.
- `tools/package/native_oled_adt.py`:
  - `MODEL = 'Nintendo Switch (OLED model)'`
  - `DISPLAY_DOT_PITCH = 210` (7.0″ at 1280×720)
  - `COMPATIBLE = ('nvidia,fric', 'nintendo,aula', 'nintendo,nx', 'nvidia,tegra210b01')`
- `kernel/xnu-12377.121.6/osfmk/arm64/cpu.c:136-137` —
  `model[] = "NintendoSwitchOLED"`, `compatible[] = "nintendo,aula"`.
- `tools/package/adt_edit.py` — `switch_idle_board` matches
  `nintendo,aula`; the ADT board identity is set from Apple's tree.
- `boot/loader/stamps.h` — `SWITCH_STAMP_UBOOT_DTB /* oled-sku3.dtb in place */`.

### 3. Sleep / wake
- `drivers/SwitchSuspend/*` (e.g. `SwitchSuspend.cpp:18`, `SwitchSc7Wake.h:39`,
  `SwitchWakeSources.h:321`) cite OLED DTBs, pinmux (`0x3000 + ...`),
  PMC wake events and the OLED's active-low wiring. These need checking
  per board.

### 4. GPIO / pinmux
- `drivers/TegraGPIO/TegraGPIO.h:21` — “Pins used by Switch drivers
  (Switch OLED, tegra210b01-fric DTB; switchroot tegra210b01-nx-common.dtsi)”.

### 5. Charge / power / USB-PD
- `drivers/SwitchUSB/SwitchPD.cpp`, `SwitchPDPolicy.h`, `XusbHostPower.cpp`
  — reference the BQ24193 charger and BM92T36 USB-PD (T210B01 boards).
- Lite has a smaller battery (3570 mAh vs 4310 mAh) and a different board;
  charging/power tree may differ.

### 6. Input / buttons
- `drivers/SwitchJoyCon/*` — Joy-Con on rails and Bluetooth. **Switch Lite
  has no rails / detachable Joy-Cons** — its buttons are built in and the
  Lite has no Joy-Con pairing.
- `drivers/SwitchButtons/*`, `SwitchCapture` — verify the Lite's button layout
  and mapping (built-in controls, no Joy-Con rails).

### 7. UI scale
- `kernel/switch/include/switch/ui_scale.h` — pixels per point on the
  720×1280 panel: scales 1, 1.25, 1.6. All models are 720p, but physical
  size differs (5.5″ / 6.2″ / 7.0″), so dot pitch should be per model.

### 8. Bluetooth / Wi-Fi / audio
- Shared T210B01 chips (BCM4356A3 firmware in `bazel/pinned/firmware/BCM4356A3.hcd`).
  Confirm per model with actual hardware.

## Suggested porting order

1. **V2 next** (6.2″ LCD, has Joy-Con rails, same Mariko SoC): add its DTB,
   panel init + backlight power, model strings.
2. **Lite last** (5.5″ LCD, no rails, built-in controls): V2 work plus input
   and dot-pitch changes.

## Reference sources

- [switchroot L4T](https://gitlab.com/switchroot) and
  [switch-l4t-kernel-4.9](https://github.com/CTCaer/switch-l4t-kernel-4.9) —
  board DTBs for the Switch family
- [hekate](https://github.com/CTCaer/hekate) — `bdk` board/panel definitions
  (`PANEL_SAM_AMS699VC01`, etc.)
- Upstream's `docs/how-it-works.mdx` and `docs/what-works.mdx`
