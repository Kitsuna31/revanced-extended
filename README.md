> [!CAUTION]
> **Only download ReVanced eXtended files from the official GitHub Releases page. Do not use random websites, mirrors, or unofficial Telegram channels — many of them impersonate ReVanced or Morphe and distribute repackaged or malicious builds.**
>
> Official downloads: [**Download Latest Releases**](https://github.com/Kitsuna31/revanced-extended/releases)

# ReVanced eXtended

[![CI](https://github.com/Kitsuna31/revanced-extended/actions/workflows/ci.yml/badge.svg?event=schedule)](https://github.com/Kitsuna31/revanced-extended/actions/workflows/ci.yml)

Get the [**Latest CI Release**](https://github.com/Kitsuna31/revanced-extended/releases/latest).

ReVanced eXtended is an unofficial project that automatically builds patched **YouTube** and **YouTube Music** apps using [Morphe patches](https://github.com/MorpheApp/morphe-patches) and the [Morphe CLI](https://github.com/MorpheApp/morphe-cli). It provides standalone APKs for non-root users and root modules for Magisk and KernelSU.

> [!IMPORTANT]
> ReVanced eXtended is not an official ReVanced or Morphe release and is not endorsed by either team. Patches and the CLI come from the Morphe project. Report patch bugs to Morphe and builder/module bugs to this repository.

## Table of Contents

- [Introduction](#introduction)
- [Features](#features)
- [Download Guide](#download-guide)
- [Installation Guide](#installation-guide)
- [Using the Module](#using-the-module)
- [Updating](#updating)
- [Uninstallation](#uninstallation)
- [Supported Architectures](#supported-architectures)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Building from Source (Optional)](#building-from-source-optional)
- [Credits](#credits)

## Introduction

ReVanced eXtended provides:

- **Patched YouTube** and **patched YouTube Music**.
- **Standalone APKs** (`.apk`) for non-root devices. These require [MicroG-RE](https://github.com/MorpheApp/MicroG-RE) for Google sign-in.
- **Root modules** (`.zip`) for Magisk and KernelSU. These mount the patched app over the installed YouTube or YouTube Music app.

| | Standalone APK | Root module |
|---|---|---|
| Root access | Not required | Required |
| File type | `.apk` | `.zip` |
| MicroG required | Yes | No |
| Reboot required | No | Yes |
| Handles the stock app version | No | Yes — can install the matching stock version |
| Action button to enable/disable patching | No | Yes |

### Important notes

- A root module only works when the installed app version matches the version the module was built for. If the app is updated by the Play Store, the module stops mounting until a matching module is flashed.
- Root modules require Magisk or KernelSU and a reboot.
- Standalone APKs require a compatible MicroG build for sign-in.
- The module does not guarantee that SafetyNet or Play Integrity checks will pass.

## Features

- Latest patches downloaded automatically at build time.
- Smaller APKs with unused native libraries removed.
- Automated GitHub Actions builds and releases.
- Standalone APKs for non-root users.
- Root modules for Magisk and KernelSU.
- Support for `arm64-v8a`, `arm-v7a`, `x86_64`, `x86`, and universal (`all`) builds.
- Automatic stock app installation and handling during module flashing.
- Faster startup through Android's `speed-profile` app compilation.
- Module updates through supported root managers.
- Action button to enable or disable module mounting without rebooting.

## Download Guide

All official files are available on the [**official releases page**](https://github.com/Kitsuna31/revanced-extended/releases). Never use third-party sites or repacked files.

### File naming

| File | Type | Use |
|---|---|---|
| `youtube-morphe-v<version>-<arch>.apk` | APK | Patched YouTube, non-root |
| `youtube-music-morphe-v<version>-<arch>.apk` | APK | Patched YouTube Music, non-root |
| `youtube-morphe-module-v<version>-<arch>.zip` | Module | Patched YouTube, Magisk / KernelSU |
| `youtube-music-morphe-module-v<version>-<arch>.zip` | Module | Patched YouTube Music, Magisk / KernelSU |

- **`.apk`** files install like normal apps and are for **non-root** devices.
- **`.zip`** files are root modules for **Magisk or KernelSU**.
- Files starting with `youtube-music-` are for YouTube Music.
- Files starting with `youtube-` are for YouTube.
- `<version>` is the stock app version the build targets.
- `<arch>` is the CPU architecture such as `arm64-v8a`, `arm-v7a`, `x86_64`, `x86`, or `all`.

### Which file should I download?

| Setup | Download |
|---|---|
| Rooted (Magisk or KernelSU), YouTube | `youtube-morphe-module-v<version>-<arch>.zip` |
| Rooted (Magisk or KernelSU), YouTube Music | `youtube-music-morphe-module-v<version>-<arch>.zip` |
| Not rooted, YouTube | `youtube-morphe-v<version>-<arch>.apk` + MicroG-RE |
| Not rooted, YouTube Music | `youtube-music-morphe-v<version>-<arch>.apk` + MicroG-RE |

## Installation Guide

### Root Installation (Magisk)

**Requirements:** Magisk, the correct module ZIP for your architecture, and enough free storage.

1. Download the correct module ZIP from the [**official releases page**](https://github.com/Kitsuna31/revanced-extended/releases).
2. Open the **Magisk** app and go to **Modules**.
3. Tap **Install from storage** and select the ZIP.
4. Wait until flashing finishes.
5. **Reboot** your device.
6. Open the Modules tab and confirm the module is enabled with no error.
7. Open YouTube or YouTube Music and confirm it works.

**If the installer says the app is a system app:** the installer creates a temporary mount to hide the system copy, then asks you to **reboot and flash the same ZIP again**. Follow that instruction.

### Root Installation (KernelSU)

**Requirements:** KernelSU and the correct module ZIP for your architecture.

1. Download the correct module ZIP from the [**official releases page**](https://github.com/Kitsuna31/revanced-extended/releases).
2. Open **KernelSU Manager** and go to **Modules**.
3. Tap **Install** and select the ZIP.
4. Wait until installation finishes and **reboot** your device.
5. Check that the module is enabled with no error, then open the app to confirm it works.

**Important KernelSU setting:** if KernelSU's **Unmount modules** feature is enabled for YouTube or YouTube Music, the module mount is hidden and the patch will not work. The installer tries to configure a profile automatically; if it asks you to act, disable **Unmount modules** for the app and reboot or re-enable the module.

**System app detected:** use the same steps as Magisk — **reboot and flash the module again**.

### Non-Root Installation

**Requirements:** the correct APK for your architecture and [MicroG-RE](https://github.com/MorpheApp/MicroG-RE).

1. Download the patched APK from the [**official releases page**](https://github.com/Kitsuna31/revanced-extended/releases).
2. Install [MicroG-RE](https://github.com/MorpheApp/MicroG-RE) and open it once.
3. Install the patched APK. Allow "install unknown apps" if Android asks.
4. Open YouTube or YouTube Music and sign in with MicroG. If no sign-in prompt appears, add your Google account in MicroG settings and reopen the app.

**Common issues:**

- **"App not installed" or signature conflict:** uninstall the official app first (back up important data), then try again. Builds with a changed package name may install alongside the official app.
- **Sign-in fails:** open MicroG settings, check that your account is added, and allow MicroG to run in the background.
- **App closes immediately:** make sure you downloaded the correct architecture and that the APK downloaded completely.

## Using the Module

After flashing, the module stores the patched APK at `/data/adb/rvhc/` and mounts it over the installed app's `base.apk` when Android boots. The original app remains underneath; the module only overlays the patched APK at runtime.

- **After a reboot:** the module waits for Android to finish starting, checks that the app version matches, then mounts the patched APK. The app is force-stopped so it opens with the patch active.
- **Stock app handling:** if the module includes the stock APK, it installs the matching stock version during flashing when needed. If the installed version does not match and no stock APK is included, the module will not mount.
- **Action button:** pressing the module's action button in Magisk or KernelSU disables or re-enables mounting immediately. When disabled, the module shows `Disabled by action` and stays disabled after reboot until you press the button again.

**Verify it is working:**

- The module description should be normal, without `Version mismatch` or `Disabled by action`.
- The app's patched features should be visible.
- The action button output shows whether the patched APK is currently mounted.

**Version mismatch:** if the Play Store updates the original app, the module shows `Version mismatch` and stops mounting. Flash a module built for the installed version, or let a module with the bundled stock APK restore the matching version. Use [zygisk-detach](https://github.com/j-hc/zygisk-detach) to prevent Play Store updates.

## Updating

### Root modules

- **Through the root manager:** CI-built modules include update information and can be updated from the Modules tab of Magisk or KernelSU if the manager supports it. Locally built modules do not include update information.
- **Manually:** download the newest module ZIP from the [**official releases page**](https://github.com/Kitsuna31/revanced-extended/releases), flash it over the existing module, and reboot.
- **Compatibility:** use a module that matches the installed YouTube or YouTube Music version. A Play Store update changes the stock version and causes a version mismatch; flash a matching module or block auto-updates with [zygisk-detach](https://github.com/j-hc/zygisk-detach).

### Non-root APKs

1. Download the newer APK from the [**official releases page**](https://github.com/Kitsuna31/revanced-extended/releases).
2. Install it over the existing patched app.
3. If Android refuses the update because of a signature or package conflict, uninstall the old patched APK first. This removes app data, so back up anything important.

Keep Play Store auto-updates disabled for YouTube and YouTube Music to avoid conflicts with the patched app.

## Uninstallation

### Root modules (Magisk / KernelSU)

1. Open **Magisk** or **KernelSU Manager**.
2. Go to **Modules** and select the ReVanced eXtended module.
3. Tap **Remove** or **Uninstall**.
4. **Reboot** your device.
5. Open the original YouTube or YouTube Music app and confirm it works normally.

Uninstalling removes the stored patched APK from `/data/adb/rvhc/` and any temporary system-app script. After rebooting, the original installed app is active again. If the module installed a stock version during flashing, that stock version remains. If the app still misbehaves, reinstall the official app from the Play Store.

### Non-root APKs

1. Open **Android Settings → Apps**.
2. Select the patched YouTube or YouTube Music app.
3. Tap **Uninstall**.

## Supported Architectures

| Option | Meaning |
|---|---|
| `all` | One universal build using the all-architecture stock APK |
| `both` | Builds both `arm64-v8a` and `arm-v7a` |
| `arm64-v8a` | 64-bit ARM — most modern phones |
| `arm-v7a` | 32-bit ARM — older or 32-bit devices |
| `x86_64` | 64-bit x86 — mostly emulators |
| `x86` | 32-bit x86 — older emulators |

To check your device architecture, use a device-info app or run:

```sh
getprop ro.product.cpu.abi
```

Use `arm64-v8a` for `arm64-v8a`, `arm-v7a` for `armeabi-v7a`, and the matching name for `x86` or `x86_64`. Choosing the wrong architecture can cause installation errors or crashes. Do not assume every device supports every architecture.

## Troubleshooting

**Module installation fails**

- *Causes:* wrong architecture, low storage, corrupted ZIP, or unsupported root manager.
- *Fix:* download the correct architecture, check free storage, re-download the ZIP, and check the root manager log.

**Module does not activate**

- *Causes:* module disabled in the manager, disabled through the action button, or the app is not installed.
- *Fix:* enable the module, press the **action button** to re-enable mounting, and make sure YouTube or YouTube Music is installed.

**App crashes or does not open**

- *Causes:* version mismatch, wrong architecture, missing native libraries, or a corrupted APK.
- *Fix:* check the module description for a `Version mismatch` or reflash warning, flash the correct version/architecture, or reinstall the standalone APK. For non-root builds, make sure MicroG is installed.

**System app detected**

- *Cause:* the app is preinstalled in a system partition.
- *Fix:* reboot, then flash the same module ZIP again. The installer creates a temporary script to hide the system copy during the second attempt.

**KernelSU mounting problems**

- *Cause:* KernelSU's **Unmount modules** setting hides the module mount from the app.
- *Fix:* disable **Unmount modules** for YouTube or YouTube Music, then reboot or toggle the module with its action button.

**MicroG sign-in problems**

- *Fix:* install [MicroG-RE](https://github.com/MorpheApp/MicroG-RE), open its settings, add your Google account, allow background activity, and reopen the app.

**Play Store overwrites or breaks the patched app**

- *Fix:* disable Play Store auto-updates for YouTube and YouTube Music, or use [zygisk-detach](https://github.com/j-hc/zygisk-detach) on rooted devices. After an update, flash a module matching the installed version.

**Version mismatch**

- *Symptoms:* the module description shows `Version mismatch` and the module does not mount.
- *Fix:* flash a module built for the installed app version, or use a module with the bundled stock APK. Block future updates with [zygisk-detach](https://github.com/j-hc/zygisk-detach).

**Module update not available**

- *Cause:* the module was built locally, the root manager does not support module updates, or there is no network access.
- *Fix:* download the latest ZIP from the [**official releases page**](https://github.com/Kitsuna31/revanced-extended/releases) and flash it manually.

**Original app not restored after uninstalling**

- *Fix:* reboot again and confirm the module is removed. The uninstaller removes `/data/adb/rvhc/` and the temporary system-app script. If needed, reinstall the official app from the Play Store.

## FAQ

**Do I need root?**
Only for modules (`.zip`). Without root, use the standalone APK and [MicroG-RE](https://github.com/MorpheApp/MicroG-RE).

**What is the difference between an APK and a module?**
An APK is a normal app you install directly. A module is a Magisk/KernelSU ZIP that mounts the patched APK over the official app; it needs root and a reboot.

**Should I use Magisk or KernelSU?**
Either is supported. Use the root solution already installed on your device.

**Do I need MicroG?**
Yes for standalone APKs. Root modules do not need MicroG.

**How do I update?**
Use your root manager's module updater or flash a newer ZIP for modules. For APKs, install the newer APK over the old one. Always download from the [**official releases page**](https://github.com/Kitsuna31/revanced-extended/releases).

**How do I uninstall?**
Remove the module in Magisk/KernelSU and reboot, or uninstall the APK from Android Settings → Apps.

**Which architecture should I download?**
Check your device's CPU ABI; most modern phones use `arm64-v8a`. See [Supported Architectures](#supported-architectures).

**Which YouTube version is required?**
There is no fixed version in this repository. `version = "auto"` selects the newest version supported by the included patches during the build. Check the `<version>` in the release file name or module info.

**Why does the module need a reboot?**
The module mounts the patched APK when Android starts, and system-app handling and root-manager activation finish after a reboot.

**Can the Play Store update the original app?**
Yes. A Play Store update causes a version mismatch for modules, so disable auto-updates or use [zygisk-detach](https://github.com/j-hc/zygisk-detach).

**Where can I download official releases?**
Only from the [**official releases page**](https://github.com/Kitsuna31/revanced-extended/releases). Never use third-party mirrors.

## Building from Source (Optional)

This section is for local builds only; normal users should use the releases page.

**Requirements:** `bash`, `curl`, `jq`, `unzip`, `zip`, and Java 21.

```sh
./build.sh              # uses config.toml
./build.sh other.toml   # uses a custom config
./build.sh clean        # removes temp/, build/, and build.md
```

Outputs are placed in `build/`. On Termux, use `./build-termux.sh`.

Configuration is in `config.toml`; see [CONFIG.md](CONFIG.md) for all options. Local builds have module updates disabled. The builder also handles the MicroG-related patch automatically; manually including or excluding it is ignored with a warning.

## Credits

[j-hc](https://github.com/j-hc) for [zygisk-detach](https://github.com/j-hc/zygisk-detach) and the [script this project is based on](https://github.com/j-hc/revanced-magisk-module).

[Morphe Team](https://github.com/MorpheApp) for [MicroG](https://github.com/MorpheApp/MicroG-RE), [patches](https://github.com/MorpheApp/morphe-patches), and [CLI](https://github.com/MorpheApp/morphe-cli).

[Gnad Gnaoh](https://github.com/gnadgnaoh) for helping figure out some parts of the project.
