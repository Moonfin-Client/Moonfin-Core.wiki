# Installation

The app stores are the easiest route, see the download table in the [README](https://github.com/Moonfin-Client/Moonfin-Core#where-to-get-it). This page covers installing a release file yourself.

Download the file for your device from the [Releases page](https://github.com/Moonfin-Client/Moonfin-Core/releases). To build it yourself instead, see [Building from Source](Building-from-Source).

## Which file do I need?

| Platform | File | Notes |
|---|---|---|
| **Android (phones and tablets)** | `Moonfin_Android_v<version>.apk` | |
| **Android TV / Google TV** | `Moonfin_AndroidTV_v<version>.apk` | TV (leanback) build |
| **Fire TV** | `Moonfin_AndroidTV_v<version>.apk` | Same TV build, sideloaded. The [Amazon Appstore](https://www.amazon.com/Moonfin/dp/B0H76BG3DW) listing is the easy route and updates itself |
| **iOS** | `Moonfin_iOS_v<version>_unsigned.ipa` | Unsigned, for self-signing |
| **Apple TV (tvOS)** | `Moonfin_tvOS_v<version>_unsigned.ipa` | Unsigned, for self-signing |
| **Windows (x64)** | `Moonfin_Windows_v<version>.exe` | Installer |
| **Windows (ARM64)** | `Moonfin_WindowsARM64_v<version>.exe` | Native ARM64 installer |
| **macOS** | `Moonfin_macOS_v<version>.dmg` | |
| **Linux (x64)** | `Moonfin_Linux_v<version>.<ext>` | AppImage, deb, rpm, snap, flatpak, or tar.gz |
| **Linux (ARM64)** | `Moonfin_LinuxARM64_v<version>.<ext>` | Same formats, built natively for aarch64 |
| **Web** | No download needed | Served by the Moonbase plugin as an installable PWA |

Minimum OS versions: Android 7.0, Fire OS 6, iOS 16.0, tvOS 17.0, macOS 14.0.

## Arch Linux (AUR)

Install from the AUR using any of these commands:

```bash
yay -S moonfin
paru -S moonfin
pamac build moonfin
```

If you use another AUR helper, substitute the command accordingly.

## Web

Moonfin runs in the browser as an installable PWA served through the [Moonbase server plugin](https://github.com/Moonfin-Client/Plugin), with an in-browser theme editor. Nothing needs to be installed on the client.

<details>
<summary><b>Advanced:</b> Linux notes</summary>

The AppImage supports in-place delta updates via zsync, so an update only downloads what changed. The generic build also works on openSUSE.

</details>
