> [!CAUTION]
> **Do not download modules or APKs from third-party sources such as random websites found on Google, mirror sites, or unofficial Telegram channels. Many of them impersonate ReVanced / Morphe and distribute repackaged or malicious builds.**
>
> Only download releases from the official repository:
> [**Download Latest Releases**](https://github.com/Kitsuna31/revanced-extended/releases)

# ReVanced eXtended

[![CI](https://github.com/Kitsuna31/revanced-extended/actions/workflows/ci.yml/badge.svg?event=schedule)](https://github.com/Kitsuna31/revanced-extended/actions/workflows/ci.yml)

Get the [**Latest CI Release**](https://github.com/Kitsuna31/revanced-extended/releases/latest).

**ReVanced eXtended** is an unofficial, automated build project that patches **YouTube** and **YouTube Music** using [Morphe patches](https://github.com/MorpheApp/morphe-patches) and the [Morphe CLI](https://github.com/MorpheApp/morphe-cli). It produces either standalone patched APKs (non-root) or root modules (Magisk / KernelSU).

> [!IMPORTANT]
> ReVanced eXtended is **not** an official ReVanced or Morphe release and is not affiliated with or endorsed by the ReVanced or Morphe teams. Patches and CLI are provided by the Morphe project; this repository only automates downloading stock APKs, patching them, signing them and packaging the results. Report patch/CLI bugs to the Morphe project and builder/module bugs to this repository.

## Table of Contents

- [Introduction](#introduction)
- [Features](#features)
- [Download Guide](#download-guide)
- [Installation Guide](#installation-guide)
  - [Root Installation – Magisk](#a-root-installation--magisk)
  - [Root Installation – KernelSU](#b-root-installation--kernelsu)
  - [Non-Root Installation](#c-non-root-installation)
- [How to Use the Installed Module](#how-to-use-the-installed-module)
- [Updating](#updating)
- [Uninstallation](#uninstallation)
- [Supported Architectures](#supported-architectures)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Configuration and Building (Optional)](#configuration-and-building-optional)
- [Credits](#credits)

## Introduction

ReVanced eXtended provides:

- **Patched YouTube** builds (`com.google.android.youtube`).
- **Patched YouTube Music** builds (`com.google.android.apps.youtube.music`).
- **Standalone APKs** for non-root users. These are installed like normal applications and require [MicroG](https://github.com/MorpheApp/MicroG-RE) for Google sign-in.
- **Root modules** for Magisk and KernelSU. These keep the patched APK inside the root partition space and bind-mount it over the installed YouTube / YouTube Music application, so the application uses the patched APK without modifying the official APK stored in `/data`.

### Root module vs. standalone APK

| | Standalone APK | Root module (Magisk / KernelSU) |
|---|---|---|
| Root required | No | Yes |
| File type | `.apk` | `.zip` |
| Installation method | Android package installer | Root manager module installer |
| MicroG required | Yes | No |
| Modifies/mounts system app files | No | Yes — bind-mounts the patched APK over `base.apk` |
| Handles stock app version | No | Yes — can install the bundled stock version |
| Reboot to apply | No | Yes |
| Action button (enable/disable mount) | No | Yes |

### Compatibility and limitations

- The module requires the installed YouTube / YouTube Music version to **match** the version the module was built for. If the app is updated to a different version (for example by the Play Store), the module refuses to mount until a matching module is flashed. See [Troubleshooting](#troubleshooting).
- Standalone APKs require a compatible MicroG build for sign-in. ReVanced eXtended does not include MicroG.
- Root modules require **Magisk** or **KernelSU** (the installer checks for both) and a reboot.
- Patches and application versions are provided by the Morphe project and the stock APK download sources. Not every app version is supported by every patch; builds default to the latest version supported by the included patches.
- The module attempts to avoid obvious root-detection paths (for example, it stores the patched APK outside the module directory), but it does **not** guarantee that SafetyNet / Play Integrity checks will pass.

## Features

- **Latest patches** — patches are downloaded from the configured patches source at build time, so builds stay current with upstream Morphe releases.
- **Smaller APKs** — unnecessary native libraries for other CPU architectures are stripped from build inputs, reducing the final size.
- **Automated builds** — GitHub Actions builds the APKs and modules automatically on a schedule and publishes them as releases.
- **Standalone APK support** — produces installable non-root APKs.
- **Magisk support** — modules are installable and updatable through the Magisk app.
- **KernelSU support** — modules are installable through KernelSU Manager, with KernelSU profile handling.
- **Multiple CPU architectures** — builds for `arm64-v8a`, `arm-v7a`, `x86_64`, `x86`, or a universal variant.
- **Automatic stock app handling** — modules can include the stock APK and install the correct stock version during flashing, including handling system-app conflicts and signature mismatches.
- **Odex recompilation** — after installation, the patched app is compiled with Android's `speed-profile` compiler filter for faster startup and smoother performance.
- **Module update mechanism** — modules built by CI include an `updateJson` entry so supported root managers can check for and download new module versions.
- **Action button** — the module's action button in Magisk / KernelSU can disable and re-enable mounting without rebooting.
- **Standalone or both** — configure per app whether to build `apk`, `module`, or `both`.

## Download Guide

### Official source

All official downloads are on the GitHub Releases page:

[**Download Latest Releases**](https://github.com/Kitsuna31/revanced-extended/releases)

Never use third-party sites, mirrors, or repacked modules.

### File naming

Releases contain files named after the app, brand, version, architecture and build type:

| File pattern | Type | Description |
|---|---|---|
| `youtube-morphe-v<version>-<arch>.apk` | Standalone APK | Patched YouTube for non-root installation |
| `youtube-music-morphe-v<version>-<arch>.apk` | Standalone APK | Patched YouTube Music for non-root installation |
| `youtube-morphe-module-v<version>-<arch>.zip` | Root module | Patched YouTube module for Magisk / KernelSU |
| `youtube-music-morphe-module-v<version>-<arch>.zip` | Root module | Patched YouTube Music module for Magisk / KernelSU |

> [!NOTE]
> The exact file names depend on the configuration used for the release. `morphe` in the file name comes from the configured brand (`rv-brand = "Morphe"`). The `<version>` is the **stock application version** the build is based on (for example `20.x.x`), not the version of the build script. The module's `module.prop` also includes the patches version.

### How to identify the right file

- **`.apk`** files are standalone applications installed with Android's package installer. Use these if you are **not rooted**.
- **`.zip`** files are Magisk / KernelSU modules. Use these if you are **rooted** and want an automatic bind-mount installation.
- **YouTube** files start with `youtube-`.
- **YouTube Music** files start with `youtube-music-`.
- Root modules always contain `-module-` in the file name.
- The architecture is the suffix before the file extension, for example `arm64-v8a`, `arm-v7a`, `x86_64`, `x86`, or `all`.

### Which file should I download?

| Your setup | Download |
|---|---|
| Rooted with Magisk, YouTube | `youtube-morphe-module-v<version>-<arch>.zip` for your architecture |
| Rooted with Magisk, YouTube Music | `youtube-music-morphe-module-v<version>-<arch>.zip` for your architecture |
| Rooted with KernelSU, YouTube | `youtube-morphe-module-v<version>-<arch>.zip` for your architecture |
| Rooted with KernelSU, YouTube Music | `youtube-music-morphe-module-v<version>-<arch>.zip` for your architecture |
| Not rooted, YouTube | `youtube-morphe-v<version>-<arch>.apk` + MicroG |
| Not rooted, YouTube Music | `youtube-music-morphe-v<version>-<arch>.apk` + MicroG |

## Installation Guide

### A. Root Installation – Magisk

**Requirements**

- A device rooted with **Magisk**.
- The correct module `.zip` for your device architecture and for the app you want to patch.
- Enough free storage for the module.

**Steps**

1. Download the correct module ZIP from the [official releases page](https://github.com/Kitsuna31/revanced-extended/releases).
2. Open the **Magisk** app.
3. Go to the **Modules** tab.
4. Tap **Install from storage**.
5. Select the downloaded module ZIP.
6. Wait for Magisk to flash the module and finish its installer output.
7. **Reboot** the device.
8. After reboot, open the Modules tab and confirm the module is enabled and its description does not show an error.
9. Open YouTube or YouTube Music and confirm it starts normally.

> [!NOTE]
> If the module includes the stock app (the default `include-stock = "merged"`), the installer may update the installed app to the version the module was built for. If the installed app version does not match and no stock APK is bundled, flashing aborts with a version mismatch error.

**If the app is detected as a system app**

The installer checks whether the app is installed in a system partition (`/system`, `/product`, etc.). If it is, the installer:

1. Creates `/data/adb/post-fs-data.d/<package>-uninstall.sh` containing a temporary `tmpfs` mount over the original app directory.
2. Prints a message telling you to **reboot and reflash the module**.
3. Stops the installation.

Follow the instruction: **reboot, then flash the same module ZIP again**. On the second run the system copy is hidden by the temporary mount and installation can continue.

### B. Root Installation – KernelSU

**Requirements**

- A device rooted with **KernelSU**.
- The correct module `.zip` for your device architecture.

**Steps**

1. Download the correct module ZIP from the [official releases page](https://github.com/Kitsuna31/revanced-extended/releases).
2. Open **KernelSU Manager**.
3. Go to the **Modules** tab.
4. Tap **Install** and select the downloaded module ZIP.
5. Wait for installation to finish.
6. **Reboot** the device.
7. Check the module list to verify the module is enabled and has no error in its description.
8. Open the patched app to verify it works.

**The "Unmount modules" setting**

KernelSU has an **Unmount modules** feature that hides root/module mounts from selected applications. If that feature is enabled for YouTube or YouTube Music, the patched APK mount will be hidden from the app and the module will not work correctly.

The module installer attempts to configure a KernelSU profile for the app automatically. If that fails, it prints a message asking you to open your root manager and **disable "Unmount modules" for the affected app**. Do that, then reboot or re-enable the module.

**System app detection**

KernelSU uses the same installer as Magisk. If the app is detected as a system app, follow the same instruction as above: **reboot and flash the module again**.

### C. Non-Root Installation

**Requirements**

- A non-rooted device.
- The correct standalone patched APK (`.apk`) for your architecture.
- [MicroG](https://github.com/MorpheApp/MicroG-RE) installed.

**Steps**

1. Download the standalone patched APK from the [official releases page](https://github.com/Kitsuna31/revanced-extended/releases).
2. Install [MicroG-RE](https://github.com/MorpheApp/MicroG-RE) and open it once so Android registers it.
3. Install the patched APK using your file manager or package installer. If Android asks for permission to install unknown apps, allow it for the app you are using to open the APK.
4. Open the patched YouTube or YouTube Music app.
5. When prompted, sign in using MicroG. If the sign-in screen does not appear, open **MicroG settings** and add your Google account there first, then reopen the patched app.

**Common installation issues**

- **"App not installed" / signature conflict** — if the official app is already installed and Android refuses the patched APK because of a signature or package conflict, uninstall the official app (back up anything important first) and try again. If the build uses a changed package name, it may install alongside the official app instead.
- **Sign-in fails or Google services errors** — make sure MicroG is installed and allowed to run in the background; open MicroG settings and verify that the account is registered and that MicroG has the required permissions.
- **App opens then closes** — verify you downloaded the APK matching your device architecture and that the download completed without corruption. Try downloading again from the official releases page.

## How to Use the Installed Module

This section explains what the root module actually does after installation. The behavior below is taken from the module scripts (`customize.sh`, `service.sh`, `action.sh`, `uninstall.sh`, `utils.sh`).

### What happens during installation

1. The module stops any previous mount and removes old updates/conflicts for the package if needed.
2. It checks for a system-app install and, if found, creates the temporary `post-fs-data.d` mount script and asks you to reboot and reflash.
3. It checks the installed app version against the module's target version:
   - If the installed app already matches the module version, it does not reinstall the stock app.
   - If the version does not match and the module contains a bundled stock APK, it installs that stock app version using Android's package manager (handling uninstall/retry paths for downgrade or incompatible-update errors).
   - If the version does not match and no stock APK is bundled, installation aborts with a version mismatch error.
4. It extracts the required native libraries from the stock APK into the installed app's native library directory when necessary.
5. It moves the patched APK out of the module directory to:
   ```
   /data/adb/rvhc/<module-directory-name>.apk
   ```
   This keeps the patched APK outside `/data/adb/modules`, which helps avoid some root-detection checks.
6. It sets the correct SELinux context and bind-mounts the patched APK over the installed application's `base.apk`.
7. It force-stops the app, compiles it with `cmd package compile -m speed-profile -f` for better performance, and on KernelSU configures the KernelSU profile for the app.
8. It removes the module's temporary `bin/` and `stock/` directories to save space and saves a backup of `module.prop` as `module.prop.orig`.

### How the module works after reboot

At every boot, the module's `service.sh` waits for the system to finish booting and for the package manager to become ready, then:

- Checks that the app's native library directory exists. If it is missing or the installation is broken, the module description is updated with `⚠️ Needs reflash: 'Your installation got broken...'` and mounting is skipped.
- Checks the installed app version. If it does not match the module's target version, it sets the description to `⚠️ Needs reflash: 'Version mismatch (installed:..., module:...)'` and does not mount.
- Mounts the patched APK from `/data/adb/rvhc/<module-directory-name>.apk` over the app's `base.apk` using a bind mount.
- Restores the normal module description from `module.prop.orig`.

The original stock app remains installed underneath; the module only overlays the patched APK at runtime. This is why removing the module and rebooting restores the original application.

### Module action button (enable / disable mounting)

The module's **action button** in Magisk / KernelSU toggles the mount state immediately:

- If the patched APK is currently **not mounted**, pressing the action button removes the `disabled_by_action` marker and mounts the patched APK right away. The output prints `- Enabled successfully` and lists the current mounts.
- If the patched APK is currently **mounted**, pressing the action button creates the `disabled_by_action` marker, unmounts the patched APK, force-stops the app, and changes the module description to `⛔ Disabled by action`.

While the `disabled_by_action` marker exists, `service.sh` skips mounting at boot, so the disabled state persists across reboots until you press the action button again. Pressing it again re-enables and mounts immediately.

### How to verify the patched app is active

- The module description in Magisk / KernelSU should show the normal description, not `⛔ Disabled by action` or a `⚠️ Needs reflash:` warning.
- From a root shell, the module's action script checks `/proc/mounts` for a bind mount belonging to the app package. You can inspect the same information with a root shell command such as:
  ```sh
  su -M -c grep -F com.google.android.youtube /proc/mounts
  ```
  For YouTube Music, use `com.google.android.apps.youtube.music`.
- Open the app and confirm that patched features are available. If the app behaves like the stock app, check the module description and the mount state.

### Version mismatch behavior

The module is built for a specific stock app version. If the installed app version changes (for example, Google Play updates YouTube), the module detects the mismatch and refuses to mount to avoid crashing or a broken app. The description shows:

```
⚠️ Needs reflash: 'Version mismatch (installed:<installed>, module:<module target>)'
```

To fix it, flash a newer module built for the installed version, or let a module that includes the bundled stock APK restore the matching version. Using [zygisk-detach](https://github.com/j-hc/zygisk-detach) prevents Play Store updates from breaking the module.

## Updating

### Root modules (Magisk / KernelSU)

**Updating through the root manager**

Modules produced by the official CI builds include an `updateJson` entry in `module.prop` pointing to the repository's update JSON. If your root manager supports module update checks, open the Modules tab and use the update option to download and install the latest version.

> [!NOTE]
> Module updates require the module to have been built with `enable-module-update = true` **and** with a GitHub repository context. Local builds disable module updates (`You are building locally. Module updates will not be enabled.`), so locally built modules have no `updateJson` and must be updated manually.

**Updating manually**

1. Download the new module ZIP from the [official releases page](https://github.com/Kitsuna31/revanced-extended/releases).
2. Flash it over the existing module in Magisk / KernelSU (do not remove the old module first unless instructed).
3. Reboot.

**Compatibility with the installed app**

- Update the module to a build that matches the installed app version. If the installed app is older/newer than the module target, flash a module containing the matching stock APK or update the stock app first.
- If the Play Store has already updated the original app, the module will show a version-mismatch warning after reboot. Flashing a module for that app version fixes it.
- **Risks of Play Store updates:** for root modules, a Play Store update changes the underlying stock app version, which breaks the version check and stops the module from mounting. Block automatic updates for YouTube and YouTube Music with [zygisk-detach](https://github.com/j-hc/zygisk-detach) or disable Play Store auto-update for those apps.

### Non-root APKs

1. Download the newer standalone APK from the [official releases page](https://github.com/Kitsuna31/revanced-extended/releases).
2. Install it over the existing patched app.
3. If Android refuses the update because of a signature/package mismatch or you need to move to a different package name, uninstall the old patched APK first and then install the new one. Uninstalling removes local app data, so back up anything you need first.

**Play Store risks for non-root builds**

Keep Play Store auto-updates in mind if you use the original app or a build with the original package name. A Play Store update to the original YouTube / YouTube Music app can attempt to replace or conflict with the patched app. Disable Play Store auto-updates for the app, or use [zygisk-detach](https://github.com/j-hc/zygisk-detach) (for rooted devices).

## Uninstallation

### Root modules – Magisk / KernelSU

1. Open **Magisk** or **KernelSU Manager**.
2. Go to the **Modules** tab.
3. Locate the ReVanced eXtended module (for example YouTube Morphe or YouTube Music Morphe).
4. Tap **Remove** / **Uninstall**.
5. **Reboot** the device.
6. Open the original YouTube / YouTube Music app and confirm it works normally.

During uninstallation, the module's `uninstall.sh` removes:

- `/data/adb/rvhc/<module-directory-name>.apk`
- `/data/adb/rvhc` (if empty)
- `/data/adb/post-fs-data.d/<package>-uninstall.sh` (if it was created for a system-app install)

The bind mount disappears after reboot, so the original installed (stock) app becomes active again. If the module installed a bundled stock version during flashing, that stock version remains installed and is what you will see after uninstalling the module.

> [!NOTE]
> For apps originally installed as system apps, the temporary `tmpfs` script is removed by `uninstall.sh`; a reboot is required for the original system app to be visible again. If the app still does not behave normally after a reboot, reinstall the official app from Play Store.

### Non-root APKs

1. Open **Android Settings**.
2. Navigate to **Apps** (or Apps & notifications).
3. Select the patched YouTube / YouTube Music app.
4. Tap **Uninstall**.

## Supported Architectures

The architecture determines which CPU instruction set the patched APK and its native libraries support. Choosing the wrong architecture can cause installation failure, crashes, or an "App not installed" error.

### Configuration options

| Option | Meaning |
|---|---|
| `all` | Builds a single variant marked `all`, using the universal/all-architecture stock APK from the download source. |
| `both` | Builds two variants in one run: `arm64-v8a` and `arm-v7a`. |
| `arm64-v8a` | 64-bit ARM. Used by almost all modern Android phones. |
| `arm-v7a` | 32-bit ARM. Used by older or 32-bit-only Android devices. |
| `x86_64` | 64-bit x86. Mainly Android emulators and rare x86 devices. |
| `x86` | 32-bit x86. Mainly older Android emulators. |

The module installer checks the device architecture against the module architecture for ARM builds (`arm64` vs `arm`) and aborts with `ERROR: Wrong arch` if they do not match.

### How to find your device architecture

- Install a device-info app and look for **CPU ABI / supported ABIs**, or
- In a terminal app (or via ADB) run:
  ```sh
  getprop ro.product.cpu.abi
  getprop ro.product.cpu.abilist
  ```

Typical results:

- `arm64-v8a` → download the `arm64-v8a` build.
- `armeabi-v7a` → download the `arm-v7a` build.
- `x86_64` → download the `x86_64` build.
- `x86` → download the `x86` build.

Do not assume that every device supports every architecture. Most modern phones are `arm64-v8a`; only use `arm-v7a` on devices that lack 64-bit support.

## Troubleshooting

### Module installation failed

- **Symptoms:** Flashing stops with an error in Magisk / KernelSU.
- **Possible causes:** Wrong architecture (`ERROR: Wrong arch`), insufficient storage, corrupted ZIP, or unsupported root environment.
- **Solutions:** Download the correct architecture ZIP from the [official releases page](https://github.com/Kitsuna31/revanced-extended/releases), verify the file downloaded completely, free up storage, and check the root manager logs. The installer supports Magisk and KernelSU.

### Module does not activate

- **Symptoms:** App still behaves like the stock app; module description shows `⛔ Disabled by action`, or mounting is missing.
- **Possible causes:** Module was disabled using the action button (`disabled_by_action` marker exists), module is disabled in the root manager, or the app is not installed.
- **Solutions:** Press the module's **action button** to re-enable mounting (it should print `- Enabled successfully`). Check that the module is enabled in Magisk / KernelSU. If the description shows `⚠️ Needs reflash: 'App not installed...'`, install YouTube / YouTube Music and reboot or reflash the module.

### Patched application does not open or crashes

- **Symptoms:** YouTube / YouTube Music closes immediately or shows a broken UI.
- **Possible causes:** Version mismatch, wrong architecture, missing native libraries, or corrupted APK.
- **Solutions:** Check the module description in Magisk / KernelSU for `⚠️ Needs reflash:` messages. If it reports `Version mismatch`, flash a module matching the installed app version. If it reports `Your installation got broken`, reflash the module with the correct architecture. For non-root APKs, download the correct architecture again from the official releases page. Try clearing the app cache, and make sure MicroG is installed for non-root builds.

### System app detected

- **Symptoms:** Installer prints that the app was detected as a system app, creates an uninstall script, and tells you to reboot and reflash.
- **Possible cause:** YouTube / YouTube Music is preinstalled in a system partition.
- **Solution:** Reboot the device, then flash the same module ZIP again. The installer creates `/data/adb/post-fs-data.d/<package>-uninstall.sh` to temporarily hide the system copy on boot. If installation still fails, check that the script exists and that `/data/adb/post-fs-data.d` is writable by root.

### KernelSU mounting problems

- **Symptoms:** Module is installed but the patched APK is not active, or the installer prints a message about `Unmount modules`.
- **Possible cause:** KernelSU's "Unmount modules" feature hides module mounts from the app.
- **Solution:** Open KernelSU Manager, disable **Unmount modules** for the YouTube / YouTube Music app, and reboot or toggle the module with its action button. The installer tries to apply a KernelSU profile automatically; if it prints a failure message, follow the on-screen instruction.

### MicroG sign-in problems

- **Symptoms:** The patched app opens but Google sign-in fails, or the account screen does not appear.
- **Possible causes:** MicroG is not installed, was not opened once, lacks permissions, or no account was added.
- **Solution:** Install [MicroG-RE](https://github.com/MorpheApp/MicroG-RE), open MicroG settings, add/verify your Google account, and allow MicroG to run in the background. Then reopen the patched app and sign in. Make sure you downloaded the standalone APK, not a root module, if you are not rooted.

### Play Store overwrites the patched app

- **Symptoms:** After a Play Store update, the app reverts to stock or the module stops working with a version mismatch.
- **Possible cause:** Google Play automatically updated YouTube / YouTube Music, changing the stock app version.
- **Solution:** Disable automatic updates for YouTube and YouTube Music in Play Store, or use [zygisk-detach](https://github.com/j-hc/zygisk-detach) on rooted devices. Then flash a module matching the installed version if needed.

### Incorrect architecture

- **Symptoms:** `ERROR: Wrong arch` during module flashing, "App wasn't installed" on Android, or immediate crashes for APKs.
- **Possible cause:** Downloaded a build for a different CPU architecture than your device.
- **Solution:** Check `getprop ro.product.cpu.abi` and download the matching architecture. For most phones this is `arm64-v8a`.

### Version mismatch

- **Symptoms:** Module description shows `⚠️ Needs reflash: 'Version mismatch (installed:..., module:...)'` and the module does not mount.
- **Possible cause:** The installed YouTube / YouTube Music version differs from the version the module was built for.
- **Solution:** Download a module built for the installed app version and flash it. Modules that include the stock APK (default `include-stock = "merged"`) can install their own stock version during flashing; modules with `include-stock = "disable"` require the app to already be at the matching version. To avoid future mismatches, block Play Store updates with [zygisk-detach](https://github.com/j-hc/zygisk-detach).

### Module update problems

- **Symptoms:** Root manager does not show an update for the module, or updating fails.
- **Possible causes:** The module was built locally (no `updateJson`), the root manager does not support `updateJson`, or there is no network access to the update JSON.
- **Solution:** Download the newest module ZIP from the official releases page and flash it over the installed module. Locally built modules intentionally have module updates disabled.

### Original application not restored after uninstalling

- **Symptoms:** After removing the module and rebooting, the app still behaves unexpectedly.
- **Possible cause:** The device has not been rebooted after removing the module, or the temporary system-app `post-fs-data.d` script was still active.
- **Solution:** Reboot once more and confirm the module is gone from the root manager. The module's `uninstall.sh` removes the stored patched APK, `/data/adb/rvhc`, and the `post-fs-data.d/<package>-uninstall.sh` script. If the app is still broken, reinstall the official YouTube / YouTube Music app from Play Store.

## FAQ

**Do I need root access?**
Only for the module (`.zip`) builds. If you do not have root, use the standalone APK (`.apk`) together with [MicroG](https://github.com/MorpheApp/MicroG-RE).

**What is the difference between an APK and a module?**
An APK is a normal Android application you install directly. A module is a Magisk / KernelSU ZIP that bind-mounts the patched APK over the installed original app; it requires root and a reboot.

**Should I use Magisk or KernelSU?**
ReVanced eXtended supports both. Use whichever root solution your device already uses. KernelSU users should be aware of the "Unmount modules" setting described above.

**Do I need MicroG?**
Yes for standalone non-root APKs. Root modules replace/mount over the real app and do not need MicroG.

**How do I update?**
For root modules, use your root manager's module updater if available or flash a newer ZIP manually, then reboot. For standalone APKs, install the newer APK over the existing one (uninstall first if Android reports a conflict). Always download from the [official releases page](https://github.com/Kitsuna31/revanced-extended/releases).

**How do I uninstall?**
Remove the module in Magisk / KernelSU and reboot. For standalone APKs, uninstall the app from Android Settings → Apps.

**Which architecture should I download?**
Check your device's CPU ABI (for example with `getprop ro.product.cpu.abi`). Most modern phones are `arm64-v8a`; older/32-bit devices are `arm-v7a`; emulators may be `x86_64` or `x86`.

**Why does the module require a reboot?**
The module's boot service (`service.sh`) waits for Android to finish booting and then applies the bind mount from `/data/adb/rvhc/<module>.apk` over the app's `base.apk`. Rebooting also finalizes system-app handling and root-manager module activation.

**Can Play Store update the original app?**
Yes, and you should prevent it. For root modules, a Play Store update changes the stock app version and causes a `Version mismatch` until you flash a matching module. Use [zygisk-detach](https://github.com/j-hc/zygisk-detach) or disable auto-updates in Play Store.

**Where can I download official releases?**
Only from the [**official releases page**](https://github.com/Kitsuna31/revanced-extended/releases). Never use third-party sites or mirrored modules.

## Configuration and Building (Optional)

This section is for users who want to build locally. Normal users only need the releases page.

### Requirements

- `bash`, `curl`, `jq`, `unzip`, `zip`
- Java 21

### Build commands

```sh
./build.sh              # uses config.toml
./build.sh other.toml   # uses a custom config
./build.sh clean        # removes temp/, build/ and build.md
```

Outputs are placed in `build/`:

- `youtube-morphe-v<version>-<arch>.apk` / `youtube-music-morphe-v<version>-<arch>.apk`
- `youtube-morphe-module-v<version>-<arch>.zip` / `youtube-music-morphe-module-v<version>-<arch>.zip`

On Termux, `./build-termux.sh` can set up the environment and run the build.

### Configuration reference

The main configuration is in `config.toml`. See [CONFIG.md](CONFIG.md) for all available keys and examples.

Common options:

- **Global:** `enable-module-update`, `patches-source`, `cli-source`, `rv-brand`, `patches-version`, `cli-version`, `compression-level`, `remove-rv-integrations-checks`, `parallel-jobs`.
- **Per app:** `enabled`, `build-mode`, `arch`, `version`, `included-patches`, `excluded-patches`, `exclusive-patches`, `patcher-args`, `app-name`, `module-prop-name`, `include-stock`.
- **Download sources:** `apkmirror-dlurl`, `uptodown-dlurl`, `archive-dlurl`, `direct-dlurl`.

> [!NOTE]
> The builder handles the MicroG-related patch automatically for each build mode; manually including or excluding the MicroG patch is ignored with a warning. Local builds also disable the module `updateJson` mechanism.

## Credits

[j-hc](https://github.com/j-hc) for [zygisk-detach](https://github.com/j-hc/zygisk-detach) and the [script on which this is based on](https://github.com/j-hc/revanced-magisk-module).

[Morphe Team](https://github.com/MorpheApp) for [MicroG](https://github.com/MorpheApp/MicroG-RE), [patches](https://github.com/MorpheApp/morphe-patches) and [CLI](https://github.com/MorpheApp/morphe-cli).

[Gnad Gnaoh](https://github.com/gnadgnaoh) for helping me figure some stuff out.
