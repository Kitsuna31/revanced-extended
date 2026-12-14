# ReVanced eXtended

[![CI](https://github.com/Kitsuna31/revanced-extended/actions/workflows/ci.yml/badge.svg?event=schedule)](https://github.com/Kitsuna31/revanced-extended/actions/workflows/ci.yml)

[**Latest Releases**](https://github.com/Kitsuna31/revanced-extended/releases)

ReVanced eXtended automatically builds patched versions of **YouTube** and **YouTube Music** using [Morphe patches](https://github.com/MorpheApp/morphe-patches) and the [Morphe CLI](https://github.com/MorpheApp/morphe-cli).

Available builds:
- **APK** – For non-root devices.
- **Module ZIP** – For Magisk and KernelSU.

> [!CAUTION]
> Only download files from the [official GitHub Releases](https://github.com/Kitsuna31/revanced-extended/releases). Avoid third-party websites, mirrors and unofficial Telegram channels, as they may distribute modified or malicious files.

> [!IMPORTANT]
> This is an unofficial project and is not affiliated with or endorsed by ReVanced or Morphe. Report patch-related issues to [Morphe](https://github.com/MorpheApp), and build or module issues to this repository.

## Features

- Automated builds through GitHub Actions.
- Latest Morphe patches downloaded during builds.
- Standalone APKs for non-root devices.
- Magisk and KernelSU modules.
- Support for ARM and x86 architectures.
- Unused native libraries removed to reduce APK size.
- Automatic stock app handling during module installation.
- Android `speed-profile` compilation for faster startup.
- Module updates through supported root managers.
- Action button to enable or disable module mounting.

## Downloads

All builds are available on the [**Releases page**](https://github.com/Kitsuna31/revanced-extended/releases).

### Available files

| File | Purpose |
|---|---|
| `youtube-morphe-v<version>-<arch>.apk` | YouTube APK |
| `youtube-music-morphe-v<version>-<arch>.apk` | YouTube Music APK |
| `youtube-morphe-module-v<version>-<arch>.zip` | YouTube root module |
| `youtube-music-morphe-module-v<version>-<arch>.zip` | YouTube Music root module |

- `.apk` – Install directly on non-root devices.
- `.zip` – Flash through Magisk or KernelSU.
- `<version>` – Target stock app version.
- `<arch>` – Supported CPU architecture.

### Which file do I need?

| Device | Download |
|---|---|
| Root + YouTube | YouTube module ZIP |
| Root + YouTube Music | YouTube Music module ZIP |
| Non-root + YouTube | YouTube APK + MicroG-RE |
| Non-root + YouTube Music | YouTube Music APK + MicroG-RE |

**Note:** Standalone APKs require [MicroG-RE](https://github.com/MorpheApp/MicroG-RE) for Google sign-in. Root modules do not.

## Installation

### Root (Magisk / KernelSU)

**Requirements:** Magisk or KernelSU and the correct module ZIP.

1. Download the module from [Releases](https://github.com/Kitsuna31/revanced-extended/releases).
2. Open Magisk or KernelSU Manager.
3. Go to **Modules** and select the downloaded ZIP.
4. Wait for installation to finish.
5. Reboot your device.
6. Open YouTube or YouTube Music.

**If the installer detects a system app:**

Follow the installer's instructions. It may ask you to reboot and flash the same ZIP again.

**KernelSU users:** Make sure **Unmount modules** is disabled for YouTube or YouTube Music. Otherwise, the patched APK may not mount correctly.

### Non-Root (Standalone APK)

**Requirements:** Patched APK and [MicroG-RE](https://github.com/MorpheApp/MicroG-RE).

1. Download the correct APK from [Releases](https://github.com/Kitsuna31/revanced-extended/releases).
2. Install MicroG-RE and open it once.
3. Install the patched APK.
4. Open the app and sign in through MicroG.

If sign-in does not appear, add your Google account through MicroG settings.

## Using the Root Module

The module stores the patched APK in `/data/adb/rvhc/` and mounts it over the installed app when Android starts.

To check whether it is working:
- The module should not show `Version mismatch`.
- The module should not show `Disabled by action`.
- Patched features should be available in the app.

**Enable / Disable:** Use the module's action button in Magisk or KernelSU. Mounting can be toggled without rebooting.

**Version mismatch:** The installed app version does not match the module. Install a compatible module or use a build containing the matching stock APK.

## Updating

### Root modules

- Use the update option in Magisk or KernelSU if supported.
- Alternatively, download the latest ZIP from [Releases](https://github.com/Kitsuna31/revanced-extended/releases), flash it and reboot.
- Always use a module matching the installed app version.

### Standalone APKs

1. Download the newer APK.
2. Install it over the existing patched app.
3. If installation fails because of a signature conflict, uninstall the old patched APK and install the new one.

Uninstalling the old APK removes its app data, so back up anything important first.

**Important:** Disable Play Store auto-updates for YouTube and YouTube Music to avoid version conflicts. Root users can also use [zygisk-detach](https://github.com/j-hc/zygisk-detach).

## Uninstallation

### Root modules

1. Open Magisk or KernelSU Manager.
2. Go to **Modules**.
3. Select the ReVanced eXtended module.
4. Tap **Remove / Uninstall**.
5. Reboot your device.

The original app becomes active again after reboot. The module also removes its stored patched APK from `/data/adb/rvhc/`.

### Standalone APKs

Go to **Android Settings → Apps**, select the patched app and tap **Uninstall**.

## Supported Architectures

| Architecture | Description |
|---|---|
| `all` | Universal build |
| `both` | Builds ARM64 and ARMv7 |
| `arm64-v8a` | 64-bit ARM |
| `arm-v7a` | 32-bit ARM |
| `x86_64` | 64-bit x86 |
| `x86` | 32-bit x86 |

Check your device architecture with:

```sh
getprop ro.product.cpu.abi
```

Choose the matching architecture when downloading. Most modern Android phones use `arm64-v8a`.

## Troubleshooting

| Problem | Solution |
|---|---|
| Module installation fails | Check architecture, storage and ZIP integrity. |
| Module does not activate | Enable the module and check its action button. |
| App crashes | Check app version, architecture and APK integrity. |
| System app detected | Reboot and flash the same ZIP again if requested. |
| KernelSU mount fails | Disable **Unmount modules** for the affected app. |
| MicroG sign-in fails | Add your Google account in MicroG settings and allow background activity. |
| Play Store breaks the patched app | Disable auto-updates or use zygisk-detach on rooted devices. |
| Version mismatch | Install a module matching the installed app version. |
| Module update unavailable | Download and flash the latest ZIP manually. |

## Building from Source

This section is optional. If you only want to use the patched apps, download them from [Releases](https://github.com/Kitsuna31/revanced-extended/releases).

### Requirements

- Bash
- `curl`, `jq`, `unzip` and `zip`
- Java 21 or newer
- Internet connection
- Enough free storage

### Build commands

```sh
./build.sh              # Uses config.toml
./build.sh other.toml   # Uses a custom config
./build.sh clean        # Removes temp/, build/ and build.md
```

Output files are saved in `build/`.

### Platform support

| Platform | Status |
|---|---|
| Linux | Supported |
| Android (Termux) | Supported |
| Windows (WSL 2) | Recommended |
| Windows (Git Bash) | Experimental |
| macOS | Experimental / Not officially tested |

### Linux

Install the dependencies for your distribution.

**Ubuntu / Debian**

```sh
sudo apt update
sudo apt install -y git curl jq unzip zip openjdk-21-jre
```

**Fedora**

```sh
sudo dnf install -y git curl jq unzip zip java-21-openjdk
```

**Arch Linux**

```sh
sudo pacman -S --needed git curl jq unzip zip jre-openjdk
```

Clone and build:

```sh
git clone https://github.com/Kitsuna31/revanced-extended.git
cd revanced-extended
./build.sh
```

### Windows (WSL 2)

WSL 2 with Ubuntu is the recommended way to build on Windows.

1. Open PowerShell as Administrator:

```powershell
wsl --install -d Ubuntu
```

2. Restart if requested and open Ubuntu.
3. Install dependencies:

```sh
sudo apt update
sudo apt install -y git curl jq unzip zip openjdk-21-jre
```

4. Clone and build:

```sh
git clone https://github.com/Kitsuna31/revanced-extended.git
cd revanced-extended
./build.sh
```

5. Find the output files through Windows Explorer:

```text
\\wsl$\Ubuntu\home\<your-username>\revanced-extended\build
```

Building inside the Linux filesystem is faster and avoids common permission issues with `/mnt/c/`.

### Windows (Git Bash – Experimental)

Git Bash can run the builder with a few compatibility changes. WSL 2 is still the recommended option.

**Requirements:**
- Git for Windows
- Python 3.11+
- JDK 21+
- Windows `jq.exe`
- Info-ZIP `zip`

**1. Create a jq wrapper**

Place `jq.exe` in `C:/tools/rv-win` and create a file named `jq` beside it:

```sh
#!/usr/bin/env bash
set -o pipefail
/c/tools/rv-win/jq.exe "$@" | /usr/bin/tr -d '\r'
```

Make it executable:

```sh
chmod +x /c/tools/rv-win/jq
```

**2. Replace the TOML helper temporarily**

Back up the original helper:

```sh
cp bin/toml/tq-x86_64 bin/toml/tq-x86_64.orig
```

Create a replacement:

```sh
cat > bin/toml/tq-x86_64 <<'EOF'
#!/usr/bin/env bash
exec python3 - "$@" <<'PYEOF'
import sys, json, tomllib

args = sys.argv[1:]
path = None
i = 0

while i < len(args):
    if args[i] == "--file":
        path = args[i + 1]
        i += 2
    else:
        i += 1

with open(path, "rb") as f:
    data = tomllib.load(f)

print(json.dumps(data))
PYEOF
EOF

chmod +x bin/toml/tq-x86_64
```

**3. Create a Java wrapper**

```sh
mkdir -p /c/tools/rv-win/jdk-proxy/bin

cat > /c/tools/rv-win/jdk-proxy/bin/java <<'EOF'
#!/bin/bash
set -o pipefail

args=()
prev=""

for a in "$@"; do
    orig="$a"

    if [ "$prev" = "-cp" ] || [ "$prev" = "-classpath" ]; then
        a="${a//:/;}"
    elif [[ "$a" == -cp=* || "$a" == -classpath=* ]]; then
        a="${a//:/;}"
    fi

    args+=("$a")
    prev="$orig"
done

"/c/Program Files/Java/jdk-21/bin/java" "${args[@]}" | /usr/bin/tr -d '\r'
EOF

chmod +x /c/tools/rv-win/jdk-proxy/bin/java
```

Adjust the JDK path to match your installation.

**4. Prepare stock APKs if needed**

If downloading from the archive mirror is too slow, place the matching APKs in `temp/`:

```text
temp/com.google.android.youtube-<version>-all.apk
temp/com.google.android.apps.youtube.music-<version>-arm64-v8a.apk
temp/com.google.android.apps.youtube.music-<version>-arm-v7a.apk
```

The builder reuses existing files and checks their signatures against `sig.txt`.

**5. Build**

```sh
PATH="/c/tools/rv-win:$PATH" JAVA_HOME_21_X64="/c/tools/rv-win/jdk-proxy" ./build.sh
```

Restore the original helper afterwards:

```sh
mv bin/toml/tq-x86_64.orig bin/toml/tq-x86_64
```

**Note:** Git Bash builds do not include `updateJson`, so online module updates are unavailable. Test the output before installing it.

### macOS

macOS requires Bash 4 or newer and Java 21.

Install the dependencies:

```sh
brew install bash jq unzip zip openjdk@21
export PATH="$(brew --prefix openjdk@21)/bin:$PATH"
```

Clone and build:

```sh
git clone https://github.com/Kitsuna31/revanced-extended.git
cd revanced-extended
"$(brew --prefix)/bin/bash" ./build.sh
```

If using a custom configuration, set `parallel-jobs = 1` because `nproc` may not be available.

### Android (Termux)

Install Termux from [F-Droid](https://f-droid.org/) or [GitHub](https://github.com/termux/termux-app).

#### Option 1: Interactive build

```sh
git clone https://github.com/Kitsuna31/revanced-extended.git
cd revanced-extended
./build-termux.sh
```

1. Grant storage permission.
2. Allow the script to install the required packages.
3. Edit `config.toml` when prompted.
4. Select the apps and build options.
5. Confirm the build.

Finished APKs and ZIPs are copied to:

```text
/sdcard/Download/revanced-magisk-module/
```

**Note:** This helper may use or update j-hc's `revanced-magisk-module` checkout. Use Option 2 to build this repository directly.

#### Option 2: Manual build

Update Termux and install dependencies:

```sh
pkg update -y && pkg upgrade -y
pkg install -y git curl jq unzip zip openjdk-21 nano
termux-setup-storage
```

Clone the repository:

```sh
git clone https://github.com/Kitsuna31/revanced-extended.git
cd revanced-extended
```

Edit `config.toml`:

```sh
nano config.toml
```

Start the build:

```sh
./build.sh
```

Copy the output files to shared storage:

```sh
mkdir -p /sdcard/Download/revanced-extended
cp build/* /sdcard/Download/revanced-extended/
```

**Termux tips:**
- Run `termux-wake-lock` before a long build.
- Keep Termux open while building.
- If storage runs out, free some space and run `./build.sh clean`.
- Open APK files with your file manager to install them.
- Install ZIP modules through Magisk or KernelSU.
- Local Termux builds do not include online module updates (`updateJson`).

### Configuration

Edit `config.toml` to choose apps and build options.

See [CONFIG.md](CONFIG.md) for the available settings.

Local builds have module updates disabled. The builder handles the MicroG-related patch automatically; manual changes to that setting are ignored with a warning.

## Credits

- [j-hc](https://github.com/j-hc) – Original build script and [zygisk-detach](https://github.com/j-hc/zygisk-detach).
- [Morphe Team](https://github.com/MorpheApp) – [MicroG-RE](https://github.com/MorpheApp/MicroG-RE), [Morphe patches](https://github.com/MorpheApp/morphe-patches) and [Morphe CLI](https://github.com/MorpheApp/morphe-cli).
- [Gnad Gnaoh](https://github.com/gnadgnaoh) – Project assistance.
