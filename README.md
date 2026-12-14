#### ⚠️ Do not download modules from 3rd party sources like random websites you found on Google. There are many that uses my modules and impersonates ReVanced.

# ReVanced eXtended

[![CI](https://github.com/NoName-exe/revanced-extended/actions/workflows/ci.yml/badge.svg?event=schedule)](https://github.com/NoName-exe/revanced-extended/actions/workflows/ci.yml)

Get the [latest CI release](https://github.com/NoName-exe/revanced-extended/releases/latest).

Builds are configured to use [Morphe patches](https://github.com/MorpheApp/morphe-patches) and [Morphe CLI](https://github.com/MorpheApp/morphe-cli) by default, producing Morphe-branded APKs and modules for YouTube and YouTube Music.

## Features
 * Updated with the latest versions of patches.
 * Cleans APKs from unneeded libs to make them smaller.
 * Fully open-source, every binary or APK is compiled without human intervention.
 * Supports standalone APKs (`build-mode = "apk"`), root modules (`module`) or both (`both`).
 * Selectable architectures (`all`, `both`, `arm64-v8a`, `arm-v7a`, `x86_64`, `x86`).
 * Modules:
     * Recompile invalidated odex for YouTube and YouTube-Music for faster usage.
     * Receive updates from the root manager app.
     * Should not break safetynet or trigger root detections used by certain apps.
     * Handle installation of the correct version of the stock app and all that.
     * Support Magisk and KernelSU.

## Installation

### Root module (Magisk / KernelSU)
1. Download the module zip for your app and architecture from the releases page, or build it yourself (outputs are in `build/`).
2. Install the zip in your root manager:
   * **Magisk:** Modules → Install from storage → select the zip.
   * **KernelSU:** Modules → Install → select the zip.
3. Reboot.
4. If the module says the app is detected as a system app, reboot and flash the module again as instructed.
5. On KernelSU, if the module asks, disable **Unmount modules** for the patched app in the root manager.

The module keeps the patched APK in `/data/adb/rvhc` and bind-mounts it over the installed app. Do not update the app from Play Store; use [zygisk-detach](https://github.com/j-hc/zygisk-detach) to block automatic updates.

### Non-root APK
1. Install [MicroG](https://github.com/MorpheApp/MicroG-RE).
2. Install the patched APK (`*-morphe-v*.apk`) from the release or `build/`.
3. Open the app and sign in with MicroG.

### Updating and uninstalling
* **Module:** update through your root manager's module updater (if update JSON is enabled) or flash a newer module zip over the existing one. Remove the module in the root manager and reboot to uninstall.
* **Action button:** use the module's action button in Magisk/KernelSU to quickly disable or re-enable mounting without rebooting.
* **Non-root APK:** install a newer APK over the old one; uninstall it like any normal app.
* **Version mismatch:** the module requires the installed app version to match the version the module was built for. Reflash a module built for the installed version, or let the module install its bundled stock version.

## Building
1. Install the dependencies: `bash`, `curl`, `jq`, `unzip`, `zip` and Java 21.
2. Edit `config.toml` to enable/disable apps and adjust build options. See [CONFIG.md](CONFIG.md) for all available keys.
3. Run the build:

```sh
./build.sh              # uses config.toml
./build.sh other.toml   # uses a custom config
./build.sh clean        # removes temp/, build/ and build.md
```

Outputs are placed in the `build/` directory:

* `youtube-morphe-v<version>-<arch>.apk` / `youtube-music-morphe-v<version>-<arch>.apk` — non-root APKs.
* `youtube-morphe-module-v<version>-<arch>.zip` / `youtube-music-morphe-module-v<version>-<arch>.zip` — root modules.

On Termux, `./build-termux.sh` can be used to set up the environment and run the build.

## Configuration
The main configuration lives in `config.toml`. Common options:

* **Global:** `enable-module-update`, `patches-source`, `cli-source`, `rv-brand`, `patches-version`, `cli-version`, `compression-level`, `remove-rv-integrations-checks`.
* **Per app:** `enabled`, `build-mode`, `arch`, `version`, `included-patches`, `excluded-patches`, `exclusive-patches`, `patcher-args`, `app-name`, `module-prop-name`, `include-stock`.
* **Download sources:** `apkmirror-dlurl`, `uptodown-dlurl`, `archive-dlurl`, `direct-dlurl`.

See [CONFIG.md](CONFIG.md) for the full reference and examples.

## Notes
* Use [zygisk-detach](https://github.com/j-hc/zygisk-detach) to block Play Store from updating YouTube and YouTube-Music.
* Non-root versions of YouTube and YouTube-Music require [MicroG](https://github.com/MorpheApp/MicroG-RE) to work.

## Credits
[j-hc](https://github.com/j-hc) for [zygisk-detach](https://github.com/j-hc/zygisk-detach) and the [script on which this is based on](https://github.com/j-hc/revanced-magisk-module).

[Morphe Team](https://github.com/MorpheApp) for [MicroG](https://github.com/MorpheApp/MicroG-RE), [patches](https://github.com/MorpheApp/morphe-patches) and [CLI](https://github.com/MorpheApp/morphe-cli).

[Gnad Gnaoh](https://github.com/gnadgnaoh) for helping me figure some stuff out.
