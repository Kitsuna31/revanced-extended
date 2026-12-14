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

## Building
1. Install the dependencies: `bash`, `curl`, `jq`, `unzip`, `zip` and Java 21.
2. Edit `config.toml` to enable/disable apps and adjust build options. See [CONFIG.md](CONFIG.md) for all available keys.
3. Run the build:

```sh
./build.sh              # uses config.toml
./build.sh other.toml   # uses a custom config
./build.sh clean        # removes temp/, build/ and build.md
```

Outputs (APKs and module zips) are placed in the `build/` directory.

On Termux, `./build-termux.sh` can be used to set up the environment and run the build.

## Notes
* Use [zygisk-detach](https://github.com/j-hc/zygisk-detach) to block Play Store from updating YouTube and YouTube-Music.
* Non-root versions of YouTube and YouTube-Music require [MicroG](https://github.com/MorpheApp/MicroG-RE) to work.

## Credits
[j-hc](https://github.com/j-hc) for [zygisk-detach](https://github.com/j-hc/zygisk-detach) and the [script on which this is based on](https://github.com/j-hc/revanced-magisk-module).

[Morphe Team](https://github.com/MorpheApp) for [MicroG](https://github.com/MorpheApp/MicroG-RE), [patches](https://github.com/MorpheApp/morphe-patches) and [CLI](https://github.com/MorpheApp/morphe-cli).

[Gnad Gnaoh](https://github.com/gnadgnaoh) for helping me figure some stuff out.
