# Installation

The app stores are the easiest way to install Moonfin, and they keep it updated for you. Start there. The files on the Releases page are for people who can't use a store, want a version the store doesn't have yet, or run Linux.

Once installed, [Getting Started](Getting-Started) walks you through connecting to your server.

## The easy way: app stores

| Your device | Install from | How |
|---|---|---|
| **Android phone or tablet** | [Google Play](https://play.google.com/store/apps/details?id=org.moonfin.androidtv) | Open the link on the phone, or search for Moonfin in the Play Store |
| **Android TV, Google TV** (Chromecast with Google TV, Shield, Sony, TCL, Philips and others) | [Google Play](https://play.google.com/store/apps/details?id=org.moonfin.androidtv) | Open the Play Store on the TV and search for Moonfin |
| **Android, through F-Droid** | [Moonfin's F-Droid repo](https://fdroid.link/#https://fdroid.moonfin.io/repo?fingerprint=E92F0E888A61F60272533D023BE022A570CFA4933D57235EE48732D3742EBE96) | Open the link on the device to add the repo to your F-Droid app, then install Moonfin from it. The same app covers phones, tablets and TVs |
| **Fire TV, Fire TV Stick, Fire TV Cube** | [Amazon Appstore](https://www.amazon.com/Moonfin/dp/B0H76BG3DW) | Search for Moonfin on the Fire TV home screen, or send it from the link |
| **iPhone, iPad** | [App Store](https://apps.apple.com/app/moonfin/id6761283970) | Open the link on the device |
| **Apple TV** | [App Store](https://apps.apple.com/app/moonfin/id6761283970) | Open the App Store on the Apple TV and search for Moonfin |
| **Mac** | [App Store](https://apps.apple.com/app/moonfin/id6761283970) or [Homebrew](https://formulae.brew.sh/cask/moonfin) | App Store link, or `brew install --cask moonfin` in Terminal |
| **Windows** | [Microsoft Store](https://apps.microsoft.com/detail/9plb327dd51d), winget or the [installer](https://github.com/Moonfin-Client/Moonfin-Core/releases/latest) | Open the Store link, run `winget install Moonfin.Moonfin` in a terminal, or download and run the installer (see below) |
| **Arch Linux and derivatives** (Manjaro, EndeavourOS, CachyOS) | AUR | `yay -S moonfin-bin` (or `paru -S moonfin-bin`, `pamac build moonfin-bin`) |
| **Other Linux** | [Releases page](https://github.com/Moonfin-Client/Moonfin-Core/releases/latest) | Pick a package format below |
| **Web browser** | Nothing to install | Served by the [Moonbase server plugin](https://github.com/Moonfin-Client/Plugin), see [Web](#web) |

Minimum versions: Android 7.0, Fire OS 6, iOS 18.0, tvOS 18.0, macOS 15.0 (Sequoia), Windows 10. Apple devices on an older system can't install 2.8.0 and stay on 2.7.0.

Samsung (Tizen) and LG (webOS) TVs aren't covered by this app. They have their own Moonfin client, from the [Smart-TV](https://github.com/Moonfin-Client/Smart-TV) project.

Jellyfin (10.8 or newer), Emby (4.8 or newer), Plex and Silo servers all work. Silo is added by its own address, on port 8090 with Silo's Docker Compose setup or 8080 without Docker, see [Getting Started](Getting-Started#step-1-add-your-server).

## Installing a release file yourself

Go to the [Releases page](https://github.com/Moonfin-Client/Moonfin-Core/releases/latest), scroll down to **Assets**, and pick the file for your device. `<version>` in the names below stands for the version number, for example `2.5.1`.

| Platform | File |
|---|---|
| Android phones, tablets, Android TV, Google TV and Fire TV | `Moonfin_Android_v<version>.apk` |
| iPhone and iPad | `Moonfin_iOS_v<version>_unsigned.ipa` |
| Apple TV | `Moonfin_tvOS_v<version>_unsigned.ipa` |
| Windows, normal PCs | `Moonfin_Windows_v<version>.exe` |
| Windows on ARM (Snapdragon laptops) | `Moonfin_WindowsARM64_v<version>.exe` |
| Mac | `Moonfin_macOS_v<version>.dmg` |
| Linux, normal PCs | `Moonfin_Linux_v<version>.AppImage`, `.deb`, `.rpm`, `.flatpak`, `.snap` or `.tar.gz` |
| Linux on ARM (Raspberry Pi 5 and similar) | `Moonfin_LinuxARM64_v<version>.<same formats>` |

Not sure whether your Windows PC is ARM? Open Settings > System > About and read the **System type** line. Almost everyone needs the normal Windows file.

### Android phone or tablet

1. Open this page in the phone's browser and tap the `Moonfin_Android_v<version>.apk` file. Confirm the download if the browser asks.
2. Tap the finished download in the notification shade, or open the Files app and tap it there.
3. Android asks whether to allow installs from this app (Chrome or Files). Tap **Settings**, turn the switch on, go back, then tap **Install**.
4. Open Moonfin from the app drawer.

If Android says **App not installed** and you already have the Play Store version, uninstall that one first. The two are signed with different keys and Android won't let one replace the other. You will sign in to your server again afterwards.

### Android TV and Google TV

The Play Store on the TV is the easy route. To install the file instead:

1. On the TV, install the **Downloader** app from the Play Store (by AFTVnews, orange icon).
2. Open Downloader and type `github.com/Moonfin-Client/Moonfin-Core/releases/latest` in the address box. Scroll down to Assets and click `Moonfin_Android_v<version>.apk`. It's the same file phones use, and the app switches to the TV interface on its own.
3. When the download finishes, Downloader offers to install. If the TV blocks it, it opens the settings page for you. Turn on **Unknown sources** or **Install unknown apps** for Downloader, go back, and install again.
4. Moonfin appears in the apps row. If it doesn't, look under Settings > Apps > See all apps.

Other ways that work: copy the APK to a USB stick and open it with a file manager app on the TV, or use the **Send files to TV** app from a phone.

### Fire TV

The Amazon Appstore listing is the easy route and updates itself. To install the file instead:

1. Turn on unknown apps: Settings > My Fire TV > Developer Options > **Install unknown apps**. If there is no Developer Options entry, go to Settings > My Fire TV > About, select the device name seven times, then go back one screen.
2. Install the **Downloader** app from the Amazon Appstore and allow it in the Install unknown apps list.
3. Open Downloader, type `github.com/Moonfin-Client/Moonfin-Core/releases/latest`, scroll down to Assets and click `Moonfin_Android_v<version>.apk`, the same file phones use.
4. Install when asked. Moonfin shows up under Your Apps & Channels.

### iPhone and iPad

The App Store is the way for nearly everyone. The file on the Releases page is **unsigned**, which means Apple hasn't approved it for your device and you have to sign it yourself on a computer. That's called sideloading, and it has real limits:

- With a free Apple ID the app stops opening after **7 days** and has to be signed again. You can only have three sideloaded apps at once.
- With a paid Apple Developer account it lasts a year.
- Push notifications may not work in a self-signed copy.

If you still want to:

1. Install a sideloading tool on your Mac or Windows PC. **AltStore** and **Sideloadly** are the common ones. Follow that tool's own setup guide.
2. Connect the iPhone with a cable, open the tool, and add the `Moonfin_iOS_v<version>_unsigned.ipa` file. It asks for your Apple ID to sign the app.
3. On the iPhone, open Settings > General > VPN & Device Management and trust the profile with your Apple ID on it.
4. Open Moonfin from the home screen.

### Apple TV

Again, the App Store on the Apple TV is the way. Sideloading onto an Apple TV needs a Mac with Xcode, or a sideloading tool that lists Apple TV as supported, plus pairing the Apple TV with the computer over Wi-Fi (on the Apple TV: Settings > Remotes and Devices > Remote App and Devices). The same 7 day limit applies with a free Apple ID. If those words mean nothing to you, use the App Store.

### Windows

1. Download `Moonfin_Windows_v<version>.exe` and double-click it.
2. If a blue box says **Windows protected your PC**, click **More info**, then **Run anyway**. The installer is signed, but a freshly released version can still trigger this until enough people have installed it.
3. Click **Yes** when Windows asks for permission. Follow the installer. It puts Moonfin in Program Files and adds a Start menu entry.

Prefer the command line? Open a terminal and run `winget install Moonfin.Moonfin`. Later, `winget upgrade Moonfin.Moonfin` updates it.

### Mac

1. Download `Moonfin_macOS_v<version>.dmg` and double-click it. A window opens with the Moonfin icon and an Applications folder.
2. Drag Moonfin onto Applications.
3. Eject the disk image (right-click it on the desktop or in Finder > Eject) and open Moonfin from Applications or Launchpad.

One download works on both Apple silicon and Intel Macs. The app is notarized by Apple, so it opens without warnings. If a warning ever appears, right-click the app and choose Open.

Homebrew users: `brew install --cask moonfin` installs, `brew upgrade --cask moonfin` updates.

### Linux

The easiest route is [Flathub](https://flathub.org/apps/io.moonfin.moonfin): `flatpak install flathub io.moonfin.moonfin`, and it updates along with your other Flatpak apps.

To use a release file instead, pick one format. If you're unsure: **AppImage** works on any distribution, **deb** on Ubuntu, Mint, Pop!_OS and Debian, **rpm** on Fedora and openSUSE.

| Format | How to install |
|---|---|
| **AppImage** | Right-click the file > Properties > Permissions > tick **Allow executing file as program** (or run `chmod +x Moonfin_Linux_v<version>.AppImage`), then double-click it. On Ubuntu you also need `sudo apt install libfuse2` once |
| **deb** | Double-click it in your software center, or `sudo apt install ./Moonfin_Linux_v<version>.deb` |
| **rpm** | Double-click it, or `sudo dnf install ./Moonfin_Linux_v<version>.rpm` |
| **Flatpak** | Set up Flathub first if you haven't ([flatpak.org/setup](https://flatpak.org/setup/)), then `flatpak install --user ./Moonfin_Linux_v<version>.flatpak`. Start it from the app menu or with `flatpak run org.moonfin.linux` |
| **Snap** | `sudo snap install --dangerous ./Moonfin_Linux_v<version>.snap`. The flag is needed because the file doesn't come from the Snap Store |
| **tar.gz** | Extract it anywhere and run the `moonfin` program inside. You need mpv installed on the system for this one (`libmpv`), the other formats take care of it |

On a Raspberry Pi 5 or another 64-bit ARM machine, use the `Moonfin_LinuxARM64_...` files.

The release files need glibc 2.38 or newer, so Ubuntu 24.04, Debian 13, Raspberry Pi OS Trixie or later. On Raspberry Pi OS Bookworm or another Debian 12 system, install from Flathub instead. It's a separate install from the release files, so you'll sign in again there, and offline downloads don't carry over.

Moonfin runs on both Wayland and X11 sessions. Before 2.8.0, video on X11 played in software and could stutter, so update first if you see that.

<details>
<summary><b>Advanced:</b> Linux notes</summary>

- The AppImage bundles libmpv and updates itself in place through zsync, so an update only downloads what changed.
- The rpm bundles libmpv and FFmpeg too, so HEVC plays on Fedora.
- Hardware decoding uses your system's libva, so it loads the VA driver your distro installed. The deb and rpm depend on the system's libva, and the Flatpak uses its runtime's. On a system without libva, the AppImage and tarball fall back to a copy of their own so Moonfin still starts, but hardware decoding needs your distro's libva and VA driver.
- The Flatpak uses the GNOME 50 runtime (`org.gnome.Platform`), which carries the WebKitGTK the in-app web views need. Flatpak fetches it from Flathub on first install.
- The generic build also runs on openSUSE.
- The AUR package `moonfin-bin` repackages the release tarball and is updated automatically on every release.

</details>

## Web

Moonfin runs in the browser as an installable web app served by the [Moonbase server plugin](https://github.com/Moonfin-Client/Plugin). Nothing needs to be installed on the client. Once your server admin has installed the plugin, open `http://<your server address>/Moonfin/Web/` in the browser. On a phone, the browser's **Add to Home Screen** option makes it behave like an app.

## Updating

- **Store installs** (Google Play, Amazon Appstore, App Store, F-Droid) update themselves like any other app.
- **Release-file installs** on Android, Windows, macOS and Linux tell you inside the app when a new version is out. Download the new file and install it the same way as before. Your servers, sign-ins and settings are kept.
- **Homebrew:** `brew upgrade --cask moonfin`. **winget:** `winget upgrade Moonfin.Moonfin`. **AUR:** your normal system update.
- **Sideloaded iPhone or Apple TV** copies have to be signed again with the new file.

To see which version you have, open Settings > About.
