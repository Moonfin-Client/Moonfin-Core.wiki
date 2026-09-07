# Installation

Download platform artifacts from the [Releases page](https://github.com/Moonfin-Client/Moonfin-Core/releases). To build it yourself instead, see [Building from Source](Building-from-Source).

## Which file do I need?

| Platform | File | Notes |
|---|---|---|
| **Android / Android TV** | `Moonfin_Android_v<version>.apk` | The same APK installs on phones, tablets, and Android TV / Google TV (leanback) |
| **iOS** | `Moonfin_iOS_v<version>.ipa` | Default workflow output, for self-signing |
| **Windows** | `Moonfin_Windows_v<version>.exe` | x64 installer, plus a native ARM64 installer |
| **macOS** | `Moonfin_macOS_v<version>.dmg` | App bundle builds are also supported |
| **Linux (x64)** | `Moonfin_Linux_v<version>.<ext>` | Tarball / AppImage / deb / rpm / snap / flatpak, depending on tools |
| **Linux (ARM64)** | `Moonfin_LinuxARM64_v<version>.<ext>` | Same formats, built natively for aarch64 |
| **Web** | served by the Moonbase plugin | Installable PWA, no download needed |

Minimum OS versions: Android 6.0, iOS 16.0, tvOS 17.0, macOS 14.0.

## Linux updates

The AppImage supports in-place delta updates via zsync, so an update only downloads what changed. The generic build also works on openSUSE.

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

