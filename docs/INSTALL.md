# Install Guide — iPadOS on Switch OLED (reworked, step by step)

Reworked from upstream's
[docs/installation.mdx](https://github.com/brunostjohn/ios-on-switch-lmao/blob/main/docs/installation.mdx)
(commit `ba7e0fb0`) into an executable checklist. Each step ends with a
**You should see** check so you know you can move on.

> ⚠️ **Before you start:** nobody can help you if this goes wrong.
> **Back up everything on your microSD card first** — partitioning a card
> can wipe it. This process writes partitions and erases the chosen
> partition on the Switch.

> 📌 **Newer upstream docs (2026-12-30):** the live site
> <https://ios-on-switch.brunostjohn.com/installation> now says: min
> **16 GiB** free for iPadOS (32 GiB+ recommended), **25 GiB** temporary disk
> space, supports **iPadOS 27 (24B119)** and **iPadOS 17 (21H461)**, and
> offers a cross-platform `switch-ios-installer` for **macOS, Windows and
> Linux**. That installer's download links return **404** for now (no release
> published), so this guide is based on the public code at `ba7e0fb0`
> (Mac + Bazelisk flow).

---

## What you need

- [ ] **Switch OLED** that already boots **hekate** (getting a console to
  that point is its own project and is not covered here)
- [ ] **microSD card** with room for an **iOS partition of 32 GB or more**, plus
  free space on the card's FAT partition for the install image while it is
  copied
- [ ] **Mac** (Apple silicon or Intel) running macOS with **~35 GB free**,
  an internet connection, and your administrator password
  *(Alternative while no Mac is at hand: [MAC-FREE.md](MAC-FREE.md))*
- [ ] **Bazelisk** installed on the Mac (it is the only build dependency)

Install Bazelisk on the Mac (Terminal):

```bash
sudo mkdir -p /usr/local/bin
sudo curl -fL -o /usr/local/bin/bazelisk https://github.com/bazelbuild/bazelisk/releases/latest/download/bazelisk-darwin
sudo chmod +x /usr/local/bin/bazelisk
```

(Or `brew install bazelisk`.)

**You should see:** `bazelisk version` prints a version after installation.

> 📝 Note on the 128 GB SanDisk A1 card: A1 cards have lower random I/O
> than A2 cards. iPadOS will still run, but first boot and app launching may
> be slower than on an A2/U3 card.

---

## Step 1 — Make an iOS partition in hekate

1. Put the microSD card into the Switch and boot **hekate**.
2. Open **Tools → Partition SD Card**.
3. Make a **Linux** or **Android** partition at the size you want iPadOS
   to have (e.g. 64 GB), and let hekate finish.

**Rules:**
- Do **not** install Linux or Android on that partition afterwards. The
  installer turns it into iPadOS's partition and leaves all other
  partitions alone.
- Choose the size **now**: the image is built for this exact partition. If
  you repartition later, you must rebuild the image.
- Minimum is 32 GB (the container's minimum is 16 GB, plus 4 GB of free
  room for iOS to run in — the build prints the exact minimum).

**You should see:** hekate reports the partition was created successfully.

---

## Step 2 — Get the source

1. Go to the project's
   [releases](https://github.com/brunostjohn/ios-on-switch-lmao/releases),
   download **Source code (zip)** for the latest release and unzip it.
2. Open **Terminal** in the unzipped folder.

> Building from git instead? `git clone https://github.com/brunostjohn/ios-on-switch-lmao`
> also works.

**You should see:** the folder contains `BUILD.bazel`, `MODULE.bazel`,
`bazel`, `boot`, `install`, `kernel`, `tools`, …

---

## Step 3 — Build the image and copy it to the card

Put the microSD card in the Mac, then run from the source folder:

```bash
bazelisk run //:image -- --copy-to-card
```

What it does:
- finds the Switch card
- reads the size of the partition you just made in Step 1
- downloads iPadOS from Apple and the release's prebuilt parts
- builds an image that fits that partition exactly
- asks for your password **once** (to set file owners inside the image)
- copies its files to the card, then ejects it

It only adds these to the card (leaves everything else alone):
```
switchroot/ios/
bootloader/ini/ios.ini
bootloader/res/icon_ios_hue.bmp
bootloader/payloads/install-ios.bin
```

**You should see:** the build finishing with the folder `out/sd` written
and the card ejected. The first run downloads several gigabytes, so give
it time.

### Useful options

Put them after `--`:

| Option | Use it when |
|---|---|
| `--disk diskN` | More than one card is attached (`diskutil list external` shows which is which) |
| `--partition NAME` | The card has both a Linux and an Android partition |
| `--size 64G` | The card is **not** in the Mac — give the partition's exact size |
| `--out DIR` | You want the build output somewhere other than `out/sd` in the source folder |

Dry run (checks the card/size and prints the plan without downloading the
big files):

```bash
bazelisk run //:image_dry_run -- --size 64G
```

### Copying the folder yourself (no `--copy-to-card`)

The builder stops after writing the folder and prints its path. Everything in
it goes on the **root** of the SD card, merged into the existing
`bootloader` and `switchroot` folders.

⚠️ **Don't drag it in Finder** — Finder offers to *replace* existing folders,
which would delete hekate's! Use `ditto` (it merges). Replace `SWITCH SD`
with your card's name:

```bash
ditto --norsrc --noextattr out/sd "/Volumes/SWITCH SD"
diskutil eject "/Volumes/SWITCH SD"
```

---

## Step 4 — Run the installer on the Switch

1. Put the card back in the Switch and boot **hekate**.
2. Open **Payloads → install-ios.bin**.

What the installer does:
- Shows the image and the partition it will replace, with names and sizes
- If more than one partition fits, move between them with the **volume
  buttons** and press **POWER** to pick one
- On the last screen: **VOL+** erases that partition and installs iOS;
  **VOL-** cancels without writing anything
- A progress bar counts megabytes written
- At the end it says iOS is installed and **deletes the image from the card**
  to give you the space back
- Press **POWER** to go back to hekate
- If the image doesn't match the partition's size, it shows both sizes and
  refuses before writing anything (rebuild with the card in the Mac)

**You should see:** “iOS is installed”, then back in hekate.

---

## Step 5 — Boot iPadOS

In hekate, open **More Configs** and pick **iOS**.

**You should see:** the Apple logo with a progress bar.

- **First boot takes several minutes** while iPadOS sets itself up and
  installs its built-in apps.
- Later boots go from the logo straight to the Home Screen.

🎉 Done — you should now be on the iPadOS Home Screen.

---

## Updating

Build the new release's image and install it the same way (Steps 2–5).
⚠️ For now, updating **erases everything in iOS** (in-place updates don't
exist yet).

## Removing it

Delete or recreate the iOS partition with hekate's partition manager, then
delete these from the SD card:

```
switchroot/ios/
bootloader/ini/ios.ini
bootloader/res/icon_ios_hue.bmp
bootloader/payloads/install-ios.bin
```

The installer never touches anything else on the card.

---

## Troubleshooting

| Problem | Likely cause / fix |
|---|---|
| `bazelisk: command not found` | Re-run the Bazelisk install commands above |
| Build fails complaining about Xcode / SDKs | Upstream pins **Xcode 27.2 (27B52)** with Apple clang 21.0.0 and the Metal toolchain. Install that Xcode and `sudo xcode-select -s /Applications/Xcode_27.2.app` (see `bazel/host/xcode.bzl`) |
| Build asks for a password | Expected once — it sets file owners inside the APFS image |
| Installer says image doesn't match partition | The image was built for a different partition size — rebuild with the card attached, or pass `--size <exact>` |
| `bazelisk run //:image -- --copy-to-card` says more than one disk | Use `--disk diskN` (find yours with `diskutil list external`) |
| Installer refuses before writing | It shows both sizes — the build's partition size ≠ card partition size |
| Black screen / no iOS entry in hekate | Check `bootloader/ini/ios.ini` exists on the card and `switchroot/ios/` is present |
| Everything is slow the first minute | Expected on first boot; later boots are faster (JS has no JIT on this hardware) |
| Repartitioned the card later | The image is built for the exact partition size — rebuild and reinstall |
| Broken screen — can I use the TV via the dock? | hekate has **no** dock/HDMI output (menu is invisible on a broken panel), but the iPadOS kernel already has a `SwitchDisplayPort` dock-output driver whose hardware acceptance is still **pending** upstream. Workaround for no menu: `--direct` install from the Mac + hekate autoboot. See [HDMI-OUTPUT.md](HDMI-OUTPUT.md) and [HARDWARE-MODELS.md](HARDWARE-MODELS.md#broken-display--tv-output-docked--can-we-install-blind) |

For everything the project can and cannot do, see upstream's
[what-works](https://github.com/brunostjohn/ios-on-switch-lmao/blob/main/docs/what-works.mdx).
