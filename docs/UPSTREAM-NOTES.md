# Upstream notes & findings

Facts collected from `brunostjohn/ios-on-switch-lmao` on 2026-12-30.

## Repository state
- Repo: <https://github.com/brunostjohn/ios-on-switch-lmao>
- Docs site: <https://ios-on-switch-lmao.brunostjohn.com>
  (the docs source is in `docs/*.mdx` in the repo; the site was unreachable
  from our network on 2026-12-30, so we read the repo copy)
- Upstream HEAD at clone time: `ba7e0fb0` (2026-12-09)
  "SwitchJoyCon/BT: fix left rail BT reconnect loop and Home wake from SC7"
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
