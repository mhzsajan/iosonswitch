# Upstream notes & findings

Facts collected from `brunostjohn/ios-on-switch-lmao` on 2026-12-30.

## Live site vs public repo (checked 2026-12-30)

The live site is now at <https://ios-on-switch.brunostjohn.com/> (the
README's old `ios-on-switch-lmao.brunostjohn.com` link redirects there).
**The live site is built from newer, unpublished code** and differs a lot
from the public `main` (`ba7e0fb0`):

### Download links on the site (all currently 404)
The installation page offers five downloads, all under
`https://github.com/brunostjohn/ios-on-switch-lmao/releases/latest/download/`:

| Label | File |
|---|---|
| macOS (Universal) | `Switch-iPadOS-Installer-macos-universal.app.zip` |
| Windows (x64) | `switch-ios-installer-windows-x86_64.exe` |
| Windows (ARM64) | `switch-ios-installer-windows-arm64.exe` |
| Linux (x86_64) | `Switch-iPadOS-Installer-linux-x86_64.AppImage` |
| Linux (ARM64) | `Switch-iPadOS-Installer-linux-arm64.AppImage` |

We checked each URL on 2026-12-30: **all return HTTP 404**, because the
GitHub repo has **no releases at all** (`/releases` API returns `[]`).
The site's JS builds the URLs from `releases/latest/download` + filename,
and those exact filenames are what PR #2's `release/write_release_manifest.py`
and `release-assets.yml` would attach. So the links are placeholders for
a release that hasn't been published yet (the installer exists only as
PR #2 draft code).

### What the site says now
- Installation page intro: *"Install iPadOS 27 or 17 onto an existing hekate
  microSD card from **macOS, Windows, or Linux**. Your Switch games,
  Atmosphere, emuMMC, and L4T Linux stay untouched."*
- Requirements:
  - *"A modded Nintendo Switch that already boots hekate. Built on the
    Switch OLED; the V1, V2, and Lite are in beta."*
  - *"A microSD card with hekate installed and at least **16 GiB** free for
    iPadOS (32 GiB or more recommended; SD 6.0 DDR200 cards give the best
    speed)."*
  - *"A macOS, Windows, or Linux computer with an SD card reader, around
    **25 GiB** of temporary disk space, and an internet connection to
    download iPadOS straight from Apple."*
- Desktop app steps: choose Switch model (shows `Model · HEG-001`), modchip
  (`hekate`), card (`disk4`), iPadOS 27 (`24B119`) or iPadOS 17 (`21H461`),
  partition size slider (`16G` to `256G`), confirm device ID, then write.
  The computer *"downloads the official IPSW from Apple, pulls Switch wireless
  and USB firmware (reusing Switchroot files from your card if present),
  translates arm64e code, and prebuilds the Maxwell shader cache before
  writing the sealed APFS partition."*
- CLI (`switch-ios-installer`):
  - `switch-ios-installer cards list --json`
  - `switch-ios-installer plan --mode partition-and-install --card disk4 --build 24B119 --ios-size 64G --json`
  - `switch-ios-installer install --mode partition-and-install --card disk4 --build 24B119 --ios-size 64G --plan-hash <plan_hash> --dry-run --json`
  - `switch-ios-installer install ... --confirm-device disk4 --plan-hash <plan_hash> --yes --stream`
  - `switch-ios-installer plan --card disk4 --resume --json` / `resume ...`
  - `switch-ios-installer skill` and `describe --json` for agents; session
    attach/watch over local IPC
- Updating: recreates the APFS container and wipes data inside iPadOS.
- What works page now reports: **20 Working, 15 Beta, 3 Not yet, 1 Not
  supported**, including:
  - *Dock and TV output* → **Beta** (was "Not yet" in public main)
  - *iCloud, App Store, Apple Music, and Apple TV* → **Working** (public main
    said out of scope)
  - *Safari JIT*, *Passcode and passkeys*, *USB 3 accessories* → **Working**
  - *Switch V1, V2, and Lite* → **Beta**
  - *AirDrop and location* → **Beta**
  - *In-place updates* → **Not yet**
  - *iMessage and FaceTime* → **Not supported**

### Where that newer code lives
PR #2 (`install/creator`, by the author) contains a **Rust rewrite of the
installer** with native APFS format/seal/write and GPT/FAT32/exFAT handling
(604 `.rs` files under `install/`, e.g. `install/apfs_format`,
`install/apfs_seal`, `install/apfs_write`, `install/partition`,
`install/installer/src`), cross-compiled for macOS/Windows/Linux
(`bazel/desktop/defs.bzl`). macOS commands appear only in test/cross-check
shell scripts (e.g. `install/apfs_seal/seal_fixture_test.sh`). This is
exactly the Mac-free installer the live docs describe, but it is still a
draft with failing CI and no published binaries.

## Repository state
- Repo: <https://github.com/brunostjohn/ios-on-switch-lmao>
- Docs site: <https://ios-on-switch.brunostjohn.com> (the older
  `ios-on-switch-lmao.brunostjohn.com` was unreachable on 2026-12-30; the
  live site is built from newer code not yet published on GitHub)
- Upstream HEAD at clone time: `ba7e0fb0` (2026-12-09)
  "SwitchJoyCon/BT: fix left rail BT reconnect loop and Home wake from SC7"
- **The public repo is behind the live docs** (checked 2026-12-30 by subagent).
  The live docs say:
  - "This port was built on the Switch OLED; the V1, V2, and Lite are in beta."
  - "The same build detects V1, V2, Lite, and OLED at boot. Development happens
    on the Switch OLED, so expect rougher edges on other models. Switch Lite has
    no TV output."
  - A `SwitchBoard` driver is listed.
  - The public `main` has no `SwitchBoard` driver or Hoag/Lite/V2 code yet, and
    no releases/tags. The docs download link
    (`releases/latest/download/Switch-iPadOS-Installer-macos-universal.app.zip`)
    returns 404.
- Bruno St John's X posts (@brunostjohn, retrieved via fxtwitter API):
  - 2026-12-28 15:06 UTC — <https://x.com/brunostjohn/status/2137565981169918007>:
    "bought a switch lite for 20 bucks. some kid literally broke it in half.
    did some board level repair on it, replaced the casing, and modchipped it.
    now it happily boots. all this to run ipados on it."
  - 2026-12-29 19:42 UTC — <https://x.com/brunostjohn/status/2137997780715217289>:
    "well that almost works" (photo shows the Lite on stock Horizon OS setup screen).
  - 2026-12-28 17:36 UTC — reply on V1 support:
    <https://x.com/brunostjohn/status/2137603556433682785>: "idk we'll see depends on the vibes"
  - No per-driver detail was posted.
- License: **GPL-2.0-only** (project code); upstream code keeps its own licences
- Stars/forks at check: 139 ★, 36 forks
- Releases: **none published** (no release assets, only source zips)
- Issues: disabled on the repo
- CI on main: only scheduled "Sponsors" workflows visible (all failing);
  no releases were made

## Pull requests (as of 2026-12-30)
| # | State | Title | Notes |
|---|---|---|---|
| 1 | CLOSED | V2 port | not merged |
| 2 | OPEN (draft) | Desktop cross-platform iPadOS installer (draft CI smoke & cross-OS seed repro) — by author | adds `switch-ios-installer` binary for macOS/Linux/Windows; CI failed; still builds on macOS (`runs-on: xcode-27`); no releases |
| 3 | OPEN | Update links in README to working domain | docs only |
| 4 | CLOSED | Claude/compassionate wozniak 7f7kxp | not merged |

## Pinned build inputs
- `.bazelversion`: **9.3.1**
- Xcode pin (`bazel/host/xcode.bzl`): version **27.2**, build **27B52**,
  Apple clang 21.0.0 (clang-2100.4.1.1), ld 27106.1, Metal toolchain
  `Apple metal version 32023.922 (metalfe-32023.922.4)`
- UPSTREAM module: `switch-ios` v0.1.0
- macOS host tools (`tools/install/host.py`): `diskutil`, `hdiutil`, `ditto`,
  `cp`, `fsck_apfs`, `newfs_apfs`, `mkbom`, `sw_vers`, `sync`

## Build commands (upstream)
```sh
bazelisk run //:image                                  # out/sd/switchroot/ios/IOS17.SII.*
bazelisk run //:image --config=ios27                   # IOS27.SII.* beside it
bazelisk run //:image_dry_run                          # plan, no large IPSW downloads
bazelisk run //:image_to_card -- disk4                 # preview
bazelisk run //:image_to_card -- disk4 --yes           # copy + eject
bazelisk run //:image_to_card -- disk4 --direct --yes  # direct to iOS partition
bazelisk run //:image_boot                             # new boot files into an image
bazelisk run //:image -- --copy-to-card                # (guide's command)
```
Options after `--`: `--disk diskN`, `--partition NAME`, `--size 64G`,
`--out DIR`.

`--//install:prebuilt=release` takes this project's own parts from the GitHub
release of `MODULE.bazel`'s version instead of building them
(`--repo_env=SWITCH_RELEASE_DIR=<dir>` for a local copy). The release carries
nothing of Apple's.

## Docs summary (upstream)
- `docs/index.mdx` / `docs/how-it-works.mdx` — what it is and how it works
- `docs/what-works.mdx` — feature status list
- `docs/installation.mdx` — original installation guide (reworked in
  [INSTALL.md](INSTALL.md))
- `docs/contributing.mdx` — contribution notes

## Credits (upstream acknowledgements)
UniXNU / UniXNU-qemu, hekate (CTCaer), switchroot (nx-firmware, L4T kernel),
HakiOS, IOS-26-Hot, nullmoth, metal2vulkan (steelbrain), Mesa NVK, nouveau,
Linux/L4T, libvpx, Berkeley SoftFloat, brcmfmac AWDL series (André Eikmeyer),
KaiT2en t2-drop, Atmosphère, Bergamota, ios-sweet, switch-frame-tap
(TomasUribe), libdrm, libjpeg-turbo, FFmpeg, LZ4, Infineon wifi-host-driver,
Apple (XNU source).
