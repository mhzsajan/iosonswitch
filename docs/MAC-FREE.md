# Removing the Mac requirement (and the OLED-only restriction)

Goal: a user on Windows/Linux (or this Ubuntu PC) can build the install image
without owning a Mac, and eventually without a Mac at all in the process.

This file records **what we verified in upstream source** and a concrete plan.
It is a work plan, not a finished port.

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

## Options, ranked by effort

### Option 1 (fastest): build on a macOS CI runner or a Mac VM
We cannot redistribute Apple's iPadOS code, so each user must download the IPSW
themselves. But the *build machine* does not have to be a physical Mac.

- **GitHub Actions macOS runner:** run `bazelisk run //:image` on a
  GitHub-hosted macOS runner (or your own `macos` job) and download the
  `out/sd` artifact. Pros: legal (GitHub's runners ship Apple SDK), no purchase.
  Cons: hosted runners may not have **Xcode 27.2 / build 27B52** pinned in
  `bazel/host/xcode.bzl`; runner disk (~14 GB free on macOS runners) may be
  tight for a 35 GB build. Needs testing.
- **macOS VM on the Ubuntu PC (QEMU):** e.g. OSX-KVM style. Heavy, slow, and
  Apple's license restricts macOS virtualisation to Apple hardware.
- **Borrow the MacBook once:** build the image, copy `out/sd` to the card. This
  is the planned first milestone.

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
