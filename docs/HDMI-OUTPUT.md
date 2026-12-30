# Dock / HDMI output — status and plan

Goal: get the iPadOS-on-Switch output visible on a TV through the official
dock (and/or USB-C DisplayPort), which would also make a console with a
broken panel usable.

## 1. What upstream already has (verified in source, commit `ba7e0fb0`)

**Good news: a full DisplayPort output path already exists in the kernel.**

- `drivers/SwitchDisplayPort/` contains:
  - `SwitchPDAltMode.*` / `SwitchPDAltModeSteps.h` — BM92T36 USB-C
    alternate-mode negotiation, dock detection (SVID `0x057E`), dock LED,
    hub power, dock DP sleep/wake
  - `SwitchDPSession.cpp`, `SwitchDPTraining.*`, `SwitchDPModes.h`,
    `SwitchDPLink.h` — DisplayPort link training, modes, EDID handling
  - `TegraDisplayB.*`, `TegraSor1.*`, `TegraDpaux1.*` — display
    controller B scanout + SOR1 + DPAUX1
  - `SwitchExternalScreen.*`, `SwitchExternalScanout.cpp`,
    `SwitchExternalPresent.cpp`, `SwitchExternalPlanes.h`,
    `SwitchExternalWindows.h`, `SwitchExternalConvert.cpp` — the external
    screen as a clone of the panel
  - `SwitchDPCEC.*` — CEC for dock TV wake (STDP2550/RTD2172N AUX CEC
    mailbox)
  - `SwitchDisplayPort.cpp` — service + interrupts
- `drivers/SwitchDisplayPort/README.md` says:
  > "The USB-C DisplayPort path is linked into the kernel by default. A
  > native external `IOMobileFramebufferLegacy` service exists from boot
  > and reports disconnected until an EDID is available. iPadOS chooses the
  > output mode and presentation behavior."
  > "The external display is always a clone of the panel."
  > "OLED dock/TV and direct USB-C display acceptance remains pending: check
  > both orientations, reconnect, charging under USB load, audio routing, and
  > sleep/wake. TV standby must also prove AUX access with HPD low and actual
  > CEC wake. Confirm SuperSpeed when the negotiated pin assignment leaves its
  > pair free."
- `docs/what-works.mdx` still lists **"TV output through the dock"** under
  *Not yet* — i.e. implemented but **not yet accepted/verified**.
- Audio over DisplayPort: the driver publishes ELD/presence and HDA discovers
  the codec, so dock audio routing via CoreAudio should be testable too.

**So the first job is not writing a driver — it is testing the existing
DisplayPort path on hardware and triaging what fails.**

## 2. What hekate does *not* have

- hekate (CTCaer) has **no docked/HDMI output**; its Nyx UI runs only on the
  Switch's own panel. This is a long-standing "won't do" (
  [CTCaer/hekate#698](https://github.com/CTCaer/hekate/issues/698),
  [CTCaer/hekate#734](https://github.com/CTCaer/hekate/issues/734)).
  Therefore on a console with a broken panel you cannot see hekate's menu.
- Workaround to never need hekate's menu:
  - Write the image directly to the iOS partition from a Mac:
    `bazelisk run //:image_to_card -- diskN --direct --yes`
  - Auto-boot the iOS entry from `bootloader/hekate_ipl.ini`:
    ```ini
    [config]
    autoboot=1
    autoboot_list=1
    bootwait=0
    ```
    (`autoboot_list=1` reads entry #1 from `bootloader/ini/`, where
    upstream's `ios.ini` has one `[iOS]` entry; `bootwait=0` skips the wait)
- If hekate itself on TV is ever wanted, that is a much larger and separate
  project (hekate's `bdk` display driver would need DP-alt-mode bring-up and
  a docked UI), and upstream hekate maintainers have declined it.

## 3. Test plan (once a working OLED and Mac are available)

1. Build + install on a **working** OLED normally (docs/INSTALL.md).
2. Boot iPadOS, then dock the Switch on the official dock connected to a TV.
3. Check in order:
   - Does `SwitchDisplayPort` report connected? (kernel log via
     `bazel run //deploy:pull_logs -- <disk>` if needed)
   - Does the TV show a clone of the panel?
   - Both orientations, reconnect, charging while docked, audio routing,
     sleep/wake, CEC TV wake.
4. If it fails, capture logs and add them to this repo / an upstream PR.
5. Only then try the **broken-panel OLED**: `--direct` write from the Mac +
   hekate autoboot, TV attached, see if iPadOS appears on TV.

## 4. Open questions

- Does the existing driver actually work on the OLED dock with the current
  build? (upstream status: pending)
- Does iPadOS expose the external screen setting automatically (clone) or
  does it need a setting?
- Is docking hot-plug or boot-time only?
- Which iPadOS version (17.7.11 default / 26 / 27) behaves best with the
  external display path?

## References
- `drivers/SwitchDisplayPort/README.md` (upstream)
- `docs/what-works.mdx` (upstream)
- [CTCaer/hekate#698](https://github.com/CTCaer/hekate/issues/698),
  [CTCaer/hekate#734](https://github.com/CTCaer/hekate/issues/734)
- [CTCaer/switch-l4t-kernel-nvidia](https://github.com/CTCaer/switch-l4t-kernel-nvidia)
  — DP branch/CEC references cited by the driver
