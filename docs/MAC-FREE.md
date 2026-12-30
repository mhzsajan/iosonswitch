# Removing the Mac requirement (and the OLED-only restriction)

Goal: a user on Windows/Linux (or this Ubuntu PC) can build the install image
without owning a Mac, and eventually without a Mac at all in the process.

This file records **what we verified in upstream source** and a concrete plan.
It is a work plan, not a finished port.

## Measured findings on this Ubuntu 26.04 PC (2026-12-30)

Tested on the Ubuntu PC (4 cores, 15 GB RAM):

| Test | Result |
|---|---|
| Bazelisk (Linux amd64, 7.46 MB from GitHub releases) | ✅ runs; downloads Bazel per `.bazelversion` (9.3.1) |
| `bazelisk query //install:image` | ✅ prints `//install:image`, exit 0 — all packages load on Linux |
| `bazelisk build --nobuild //:image_dry_run //:boot //:kernel //:gpu //:image` | ⚠️ loaded 336 packages, configured 30,171 targets, then spent >10 minutes fetching external repos and was interrupted (605 s). Log showed repo rules running: `+fairplay+fairplay_android`, `+ipsw+ipsw_21H461_os_files`, `rules_python++python+python_3_13_aarch64-apple-darwin` (it tries to fetch macOS-targeted toolchains and IPSW-derived repos) |
| `tools/install/host.py:check_tools()` | ❌ hard-fails on Linux: requires `diskutil`, `hdiutil`, `ditto`, `cp`, `fsck_apfs`, `newfs_apfs`, `mkbom`, `sw_vers`, `sync`. Called even for `--dry-run` (`tools/install/image.py:249`) |
| Ubuntu 26.04 apt APFS tooling | ✅ available: `apfsprogs 0.2.1-4` (`mkfs.apfs`/`fsck.apfs`), `apfs-dkms` (experimental write), `libfsapfs-utils`, `python3-fsapfs` |
| Xcode pin bypass | `SWITCH_ALLOW_UNPINNED_XCODE=1` env var in `bazel/host/xcode.bzl` allows a different Xcode (prints a warning) — still needs macOS + Xcode with iPhoneOS SDK |
| Apple's cryptex sealer | ❌ macOS-only proprietary binary: `/System/Library/Filesystems/apfs.fs/Contents/Resources/apfs_prepare_cryptex` (used by `tools/install/cryptex.py:26`, called at line ~219). Also uses `lsbom`/`mkbom` |
| GitHub-hosted `xcode-27` runner | ✅ public, free for public repos (GA 2026-10-15). macOS 27.0.1 image includes **Xcode 27.2 (27B52)** at `/Applications/Xcode_27.2.app` (exact pin) + bazelisk 1.31.0 preinstalled. ⚠️ Specs: 3-core M1, 7 GB RAM, **14 GB SSD** — upstream says ~35 GB free is needed, so disk is the open question (maybe free space by deleting unused SDKs, or use `xcode-27-xlarge` paid runner) |
| GitHub `macos-26-arm64` runner | Xcode 26.6 default / 26.x only — not the 27.2 pin (would need `SWITCH_ALLOW_UNPINNED_XCODE=1`) |

## Why upstream needs a Mac

Upstream's own
[how-it-works.mdx](https://github.com/brunostjohn/ios-on-switch-lmao/blob/main/docs/how-it-works.mdx)
says it directly:

> "Building that container takes macOS's own APFS tools, which is why the image
> builder runs on a Mac and nowhere else."

There are **three** separate Mac-only dependencies in the build:

### A. Xcode & its SDKs (build-time, hard pin)
- `bazel/host/xcode.bzl` declares Xcode as "the one host input the build
  declares". It finds Xcode via `$DEVELOPER_DIR` / `xcode-select -p` and
  checks it against `XCODE_PINS`:
  - version `27.2`, build `27B52` (GitHub CI runner `xcode-27` has
    `/Applications/Xcode_27.2.app`)
  - Apple clang 21.0.0 (clang-2100.4.1.1), ld 27106.1
  - SHA-256 of iPhoneOS & MacOSX `SDKSettings.json`
  - Mach-O UUIDs of `clang` and `ld`
  - Metal toolchain: `Apple metal version 32023.922 (metalfe-32023.922.4)`
    (separately installed, checked at build)
- `.bazelversion` = **9.3.1**

### B. macOS APFS & disk tools (image builder)
- `tools/install/host.py` hard-codes these absolute paths and fails if any are
  missing:
  ```
  diskutil, hdiutil, ditto, cp, fsck_apfs, newfs_apfs, mkbom, sw_vers, sync
  ```
- Usage per file (from `grep` on commit `ba7e0fb0`):

  | File | Mac tools used |
  |---|---|
  | `tools/install/card.py` | `diskutil` ×3 |
  | `tools/install/compose.py` | `hdiutil` ×4 |
  | `tools/install/cryptex.py` | `ditto`, `mkbom` |
  | `tools/install/direct.py` | `diskutil` ×4 |
  | `tools/install/disks.py` | `diskutil` ×2, `hdiutil` ×3 |
  | `tools/install/room.py` | `newfs_apfs` |
  | `tools/install/sd.py` | `diskutil` ×4, `hdiutil` ×2 |
  | `tools/install/stages.py` | `diskutil`, `hdiutil` |
  | `tools/install/to_card.py` | `diskutil` |
  | `tools/install/host.py` | `sw_vers` |

- `tools/install/host.py:check_tools()` refuses to run without them and logs
  `sw_vers`.
- APFS container construction uses macOS's own `newfs_apfs`, mounting via
  `hdiutil attach`, Apple's cryptex sealing (`cryptex.py` uses `mkbom` +
  Apple's sealer), and `fsck_apfs` verification.
- The build also pre-compiles shaders for Mesa NVK with Apple's Metal toolchain
  on the Mac and puts the seed into the image, so iOS's first boot does not
  have to compile shaders on-device.

### C. Card writing (optional to remove)
- `tools/install/sd.py`, `card.py`, `direct.py`, `to_card.py` use `diskutil`
  for finding/mounting/ejecting the microSD card. This only matters if you let
  the Mac write the card directly (`--copy-to-card`, `--direct`). Copying the
  `out/sd` folder to the card can be done from any OS.

## Can we build the image once and share it like a Linux ISO?

**Technically yes, legally no (for public sharing).**

- Technically the image is portable: `//:image` produces
  `out/sd/switchroot/ios/IOS17.SII.*` plus the boot files, and the container
  is composed for a 1 TiB APFS container. On the Switch, `install-ios.bin`
  (or `--direct` from the host) uses `apfs_tool` to fit the container to
  whatever iOS partition size the card has (minimum = highest used block +
  4 GiB, never below 16 GiB). So one build works across OLED consoles with
  different card partition sizes.
- **But the image contains Apple's iPadOS** (system volume, binaries,
  cryptexes from Apple's IPSW), which is Apple's copyrighted software.
  Apple's licence does not allow redistributing it. Upstream deliberately
  never publishes such an image: *"The release carries nothing of Apple's:
  the IPSW is downloaded and assembled only on your Mac."* GitHub Releases
  and the project's assets are project code only.
- Practical answer: don't host or share the built image. Each user must
  generate the image on their own computer (the computer downloads the
  official IPSW from Apple directly). That is why removing the Mac requirement
  (so everyone can build with the Windows/Linux/macOS installer) is the right
  route instead of sharing an image.

## What upstream has already tried: PR #2

**PR #2 (OPEN, draft, by the author):** "Desktop cross-platform iPadOS installer
(draft CI smoke & cross-OS seed repro)"
- Adds a `switch-ios-installer` binary (GUI/TUI/CLI) with build targets for
  `linux_x86_64`, `linux_arm64`, `macos_x86_64`, `macos_arm64`,
  `windows_x86_64`, `windows_arm64` (`bazel/desktop/defs.bzl`).
- Adds CI jobs `smoke-linux` (ubuntu-latest) and `smoke-windows`
  (windows-latest).
- **But** the build job itself still runs on `runs-on: xcode-27` (a Mac), and
  its `tools/install/host.py` still requires the macOS tools
  (`diskutil`, `hdiutil`, `newfs_apfs`, `mkbom`, ...).
- Last CI runs on the `install/creator` branch: **failure** (2026-12-05 and
  earlier, 2026-11-27). The PR body says "Not ready to merge yet."
- The repository has **no releases / no prebuilt binaries** — only source
  zips.

So PR #2 gives a nicer cross-platform *client* but **does not yet make the
image build Mac-free**.

**Update (2026-12-30): the live site now advertises a newer cross-platform
installer.** <https://ios-on-switch.brunostjohn.com/installation> says:
*"Install iPadOS 27 or 17 onto an existing hekate microSD card from macOS,
Windows, or Linux"* with download buttons for macOS universal `.app.zip`,
Windows x64/ARM64 `.exe` and Linux x86_64/ARM64 `.AppImage`. All five links
currently return **404** because the repo has no releases. PR #2's branch
contains the corresponding Rust rewrite: `install/apfs_format`,
`install/apfs_seal`, `install/apfs_write`, `install/partition`, `install/disk`
and `install/installer` (604 `.rs` files under `install/`), implementing APFS
formatting/sealing/writing natively instead of shelling out to macOS tools
(macOS commands remain only in cross-check tests such as
`install/apfs_seal/seal_fixture_test.sh`). So the upstream author is already
porting away from the Mac — the binaries just aren't released yet.

## Options, ranked by effort

### Option 1 (fastest): build on a macOS CI runner or a Mac VM
We cannot redistribute Apple's iPadOS code, so each user must download the IPSW
themselves. But the *build machine* does not have to be a physical Mac.

- **GitHub Actions `runs-on: xcode-27` (public, free for public repos):**
  this image is macOS 27.0.1 with **Xcode 27.2 (27B52)** preinstalled at
  `/Applications/Xcode_27.2.app` — an exact match for `bazel/host/xcode.bzl` —
  plus bazelisk 1.31.0. Run `bazelisk run //:image` and upload `out/sd` as an
  artifact. **Open risk:** the standard runner has only 14 GB SSD while
  upstream asks for ~35 GB free; needs testing (possible mitigations: delete
  unused SDKs/tools on the runner, or use the paid `xcode-27-xlarge`).
  Also the build requires sudo once for file owners inside the image (runner
  has passwordless sudo).
- **GitHub-hosted macOS 26 runner (`macos-26`):** has Xcode 26.6 default
  only; would need `SWITCH_ALLOW_UNPINNED_XCODE=1` and may hit API/header
  differences. Not preferred.
- **macOS VM on the Ubuntu PC (QEMU):** e.g. OSX-KVM style. Heavy, slow, and
  Apple's license restricts macOS virtualisation to Apple hardware.
- **Borrow the MacBook once:** build the image, copy `out/sd` to the card. This
  is the planned first milestone.
- **Old MacBook A1278 (13″ unibody 2009–2012) with OpenCore Legacy Patcher:**
  **not suitable.** Even though OCLP can put macOS Tahoe 26 on the Mid-2012
  MacBookPro9,2, Apple's Xcode 27 release notes state:
  *"Xcode 27 will only install and run on Apple silicon Macs"* and
  *"Xcode 27 requires a Mac running macOS Tahoe 26.6 or later."*
  The pinned toolchain (Xcode 27.2, iPhoneOS 27.2 SDK, Apple clang 21) therefore
  cannot run on any Intel Mac. The last Intel Xcode is 26.6 (iOS 26.5 SDK),
  and upstream's kernel tables reference `iPhoneOS27.2.sdk` paths. The
  `SWITCH_ALLOW_UNPINNED_XCODE=1` escape hatch lets you select another Xcode
  but does not supply the 27.2 SDK. (For reference: a 13″ A1278 is a
  MacBookPro9,2/Mid-2012 for Ivy Bridge models; Apple caps it at macOS
  Catalina 10.15.7; OCLP supports Big Sur → Tahoe 26.)

### Option 2: port the image builder to Linux (the real fix)
Replace the macOS-only tools in `tools/install/` with Linux equivalents and
allow Linux hosts in `bazel/host/xcode.bzl`.

Sub-tasks:
1. **Host detection / Xcode:** make `bazel/host/xcode.bzl` accept a
   non-macOS host (or a Linux toolchain). The kernel is built from Apple's XNU
   source with Apple clang on macOS today; a Linux port needs an alternative
   Apple-targeting toolchain (e.g. `osxcross` with an Apple SDK, or
   cross-compilation via `clang -target arm64-apple-darwin` with an SDK) or
   prebuilt kernel artifacts from a macOS CI run.
2. **APFS tools on Linux:** replace
   - `newfs_apfs` → `mkfs.apfs` from [apfsprogs](https://github.com/linux-apfs/apfsprogs)
   - `hdiutil attach` → loop devices / `mount` (apfs-fuse for read-only mounting)
   - `fsck_apfs` → `fsck.apfs` (apfsprogs)
   - `mkbom` → generate BOM files in Python (the BOM format is documented)
   - `ditto` → `cp --preserve=…` / `rsync -aHAX`
   - Apple's cryptex **sealer** (cryptex.py) is the hardest piece — it uses
     macOS's own sealing code; needs research/reimplementation.
3. **Shader precompile:** `tools/gpu/shaders/*` uses Metal toolchain to
   translate/compile shaders on the host. On Linux this needs either a Metal
   compiler alternative (not available on Linux) or skipping/precompiling via a
   Mac CI step and caching the seed.
4. **Card writing:** `diskutil` calls in `card.py/sd.py/direct.py/to_card.py`
   → Linux equivalents (`lsblk`, `parted`, `udisksctl`, `mount`, `umount`).
   Or keep "build only" on Linux and copy the `out/sd` folder to the card with
   any file manager.

### Option 3: hybrid (most practical near-term)
- Build the **kernel/boot/icons** once via macOS CI (where Xcode is), then
- do the **image assembly** on Linux with APFS tools, or use the prebuilt pieces
  upstream's release provides (`--//install:prebuilt=release` takes this
  project's own parts from the GitHub release of `MODULE.bazel`'s version
  instead of building them).

## Milestones

- [ ] M1: run the official macOS flow on our own OLED once the MacBook is here
- [ ] M2: prototype a GitHub Actions macOS workflow that runs
      `bazelisk run //:image_dry_run` and `bazelisk run //:image`, uploads `out/sd`
- [ ] M3: verify whether GitHub-hosted macOS runners can satisfy the pinned
      Xcode 27.2 (or relax the pin for CI-only builds)
- [ ] M4: Linux-host prototype: allow non-darwin host, swap APFS tool wrappers
      to apfsprogs, measure what breaks
- [ ] M5: switch `//:image` to be fully Linux-capable (or document which steps
      still need macOS CI)
- [ ] M6: document a one-command flow for Windows/Linux users

## References
- Upstream repo: <https://github.com/brunostjohn/ios-on-switch-lmao>
- Upstream PR #2: <https://github.com/brunostjohn/ios-on-switch-lmao/pull/2>
- apfsprogs: <https://github.com/linux-apfs/apfsprogs>
- apfs-fuse: <https://github.com/sgan81/apfs-fuse>
