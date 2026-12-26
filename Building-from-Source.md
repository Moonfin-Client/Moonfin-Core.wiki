# Building from Source

This page takes you from a clean machine to a running Moonfin build on every platform the app ships on. For pre-built packages instead, see [Installation](Installation). For how to get a change merged, see [Development](Development).

If you only want one platform, read **Step 1** and **Step 2**, then jump to that platform under **Step 3**. Each platform section has a plain path first and an **Advanced** block at the end for release packaging and signing.

## Which platform builds where

| You want to build | You need to build on |
|---|---|
| Android and Android TV | Linux, macOS or Windows |
| iOS | macOS |
| macOS | macOS |
| Apple TV (tvOS) | macOS, Apple silicon recommended (the tvOS simulator engine is arm64 only) |
| Windows | Windows 10 or 11 (x64 or ARM64, no cross-building) |
| Linux | Linux, x86_64 or aarch64 |
| Web | Any of the above |

Samsung (Tizen) and LG (webOS) TVs aren't built from this repo. Those TVs run the separate [Smart-TV](https://github.com/Moonfin-Client/Smart-TV) client.

## Toolchain versions

These are the versions the official releases are built with. They come from `.github/workflows/build.yml`, `pubspec.yaml` and the Android Gradle files. Newer stable versions normally work, older ones often do not.

| Tool | Version | Needed for |
|---|---|---|
| Flutter | **3.50.4** stable (3.47.0 is the minimum in `pubspec.yaml`, but anything older than 3.50 rewrites `pubspec.lock`) | Everything |
| Dart | 3.14 (ships inside Flutter, nothing to install) | Everything |
| Xcode | **27.2** for iOS and **26.3** for macOS and tvOS (Flutter itself accepts 15 and recommends 16 or newer) | iOS, macOS, tvOS |
| CocoaPods | 1.16.2 or newer | iOS, macOS, tvOS. Swift packages resolve through Xcode, nothing extra to install |
| flutter-tvos toolchain | tag **v3.50.4-tvos.1.14.0** | tvOS |
| JDK | 17 (Temurin). Flutter 3.50 does not build with anything older | Android |
| Android Studio | Current stable, new enough for the Android Gradle Plugin below | Android (easiest way to get the SDK) |
| Android Gradle Plugin | 9.1.1, pinned in `android/settings.gradle.kts` | Android |
| Gradle | 9.3.1, the wrapper downloads it for you | Android |
| Kotlin | 2.4.10, pinned | Android |
| Android SDK | compileSdk 36, minSdk 24, NDK 28.2.13676358, CMake 3.22.1 | Android |
| Visual Studio | 2022 with the **Desktop development with C++** workload | Windows |
| vcpkg with libarchive | Current | Windows |
| Inno Setup | 6 | Windows installer only |
| Clang, CMake 3.13+, Ninja, pkg-config | Whatever your distro ships | Linux |

## Step 1: Install Flutter

Flutter includes Dart, so this is the only SDK you install by hand.

1. Download Flutter **3.50.4 stable** for your OS from the [Flutter SDK archive](https://docs.flutter.dev/install/archive). The latest stable also works, 3.50.4 is the tested one.
2. Extract it to a path **without spaces**. Good choices: `~/flutter` on Linux and macOS, `C:\flutter` on Windows. Do not put it inside `Program Files`.
3. Add the `bin` folder to your PATH.
   - Linux and macOS: add `export PATH="$HOME/flutter/bin:$PATH"` to `~/.bashrc` or `~/.zshrc`, then open a new terminal.
   - Windows: Settings > System > About > Advanced system settings > Environment Variables > Path > New > `C:\flutter\bin`. Open a new PowerShell window afterwards.
4. Check it works:

```bash
flutter --version
flutter doctor
```

`flutter --version` must say `3.50.x` and `channel stable`. If it shows another channel run `flutter channel stable` and then `flutter upgrade`.

`flutter doctor` prints one line per platform. Only the platform you want to build needs a green checkmark. Warnings for the others are fine to ignore.

If you already use Flutter through Homebrew, snap or FVM that is fine too, as long as `flutter --version` prints 3.50.x. FVM users can run `fvm use 3.50.4` in the repo.

## Step 2: Get the code

```bash
git clone https://github.com/Moonfin-Client/Moonfin-Core.git
cd Moonfin-Core
flutter pub get
```

`flutter pub get` downloads every Dart package, including a few forks that live on GitHub (listed under `dependency_overrides` in `pubspec.yaml`). Nothing needs patching by hand. The comment above each override in `pubspec.yaml` says what the fork changes.

It needs internet, and so does the first build on most platforms, since several plugins download prebuilt pieces while they compile.

If git shows `lib/l10n/app_localizations.dart` modified after this, discard the change unless you edited `app_en.arb`. It is regenerated on every `pub get`.

## Step 3: Build for your platform

### Android and Android TV

Builds on Linux, macOS and Windows.

#### What to install

1. Install [Android Studio](https://developer.android.com/studio). Start it once and let the setup wizard install the SDK (it lands in `~/Android/Sdk`, `~/Library/Android/sdk` or `%LOCALAPPDATA%\Android\Sdk`).
2. In Android Studio open More Actions > SDK Manager.
   - SDK Platforms tab: tick **Android 16 (API 36)**.
   - SDK Tools tab: tick **Show Package Details** at the bottom right, then tick **Android SDK Build-Tools**, **Android SDK Command-line Tools**, **Android SDK Platform-Tools**, **NDK (Side by side) 28.2.13676358** and **CMake 3.22.1**. Apply.
3. Java: Android Studio ships a JDK and Flutter finds it on its own. If `flutter doctor` complains about Java, install [Temurin 17](https://adoptium.net/) and point Flutter at it with `flutter config --jdk-dir <path to the jdk>`.
4. Accept the licenses:

```bash
flutter doctor --android-licenses
```

Answer `y` to everything. `flutter doctor` should now show **Android toolchain** with a checkmark.

Without Android Studio you can install the command-line tools and run `sdkmanager "platforms;android-36" "build-tools;36.0.0" "platform-tools" "ndk;28.2.13676358" "cmake;3.22.1"`, then `flutter config --android-sdk <path>`.

Two things you do not need to do: the Firebase file `android/app/google-services.json` is already in the repo, and Gradle downloads itself through the wrapper.

#### The flavor rule

The Android project defines product flavors, so **every** Android build and run command needs `--flavor`. Without it Flutter stops with an error that lists the flavors.

| Flavor | What it is | Application id |
|---|---|---|
| `mobile` | Phones, tablets, Android TV, Google TV and Fire TV | `org.moonfin.androidtv` |
| `mobile-beta` | The same app, installable next to the release app | `org.moonfin.androidtv.beta` |

One APK covers phones and TVs. The app checks at startup whether it's on a TV and picks the TV interface by itself. To try the TV interface on a phone or emulator, add `--dart-define=MOONFIN_FORCE_TV=true`.

#### Build

```bash
flutter build apk --release --flavor mobile --dart-define=DISTRIBUTION_CHANNEL=apk
```

The APK lands in `build/app/outputs/flutter-apk/` as `app-mobile-release.apk`. All Gradle output goes to the repo's `build/` folder, not `android/app/build`.

It contains arm64-v8a, armeabi-v7a and x86_64. Add `--split-per-abi` to get one smaller APK per architecture.

Without a release keystore the APK is signed with the debug key. It installs and works, but Android refuses to install it over a Play Store build or any build signed with another key. Uninstall the old one first.

#### Run on a device

1. On the phone: Settings > About phone > tap Build number seven times, then Settings > Developer options > USB debugging on. Plug it in and accept the prompt.
2. On a TV box: Settings > Device Preferences > About > tap Build seven times, turn on USB debugging or Network debugging, then `adb connect <tv ip>:5555`.
3. Check the device shows up, then run:

```bash
flutter devices
flutter run --flavor mobile
```

The same command works on a phone and on a TV box.

Hot reload works as usual. `flutter run` builds in debug mode, so it is slower than a release APK. Add `--release` for a fair speed test.

If Gradle dies with **Java heap space** or the daemon disappears, lower `-Xmx8G` in `android/gradle.properties` to fit your RAM. Do not commit that change.

<details>
<summary><b>Advanced:</b> release APKs, App Bundles and signing</summary>

`./build-android.sh` (or `.\build-android.ps1` on Windows) is the release recipe. It runs `flutter clean`, builds the APK and the App Bundle, copies them to the repo root as `Moonfin_Android_v<version>.apk` and `.aab`, and runs `scripts/check-android-16kb-pages.sh` over the result. CI runs it the same way. The one App Bundle goes to Google Play for phones and TVs alike.

To sign with your own key, put the keystore at `android/app/release.keystore` and create `android/keystore.properties`:

```properties
storePassword=...
keyAlias=...
keyPassword=...
# optional, for example pkcs12
storeType=
```

Both files are ignored by git. When they are missing the release build falls back to the debug key.

Version numbers: `version: x.y.z+build` in `pubspec.yaml` sets the version for every Android build, phone and TV.

Android-side unit tests run from the `android/` folder with `./gradlew testMobileDebugUnitTest`. Results land under the repo's `build/` folder.

Impeller is off in the manifest, because its GLES fallback stutters on TV box GPUs. `MoonfinApplication` turns it on at startup for phones and tablets, and for TV boxes whose GPU stays on Vulkan.

</details>

### iOS

Needs a Mac.

#### What to install

1. Install Xcode from the Mac App Store. iOS releases use 27.2, for the iOS 27 SDK that gives the app an iPhone Duo's full screen, and macOS and tvOS releases use 26.3. Anything from 16 up builds. Open it once and accept the license, then in Terminal:

```bash
sudo xcode-select -s /Applications/Xcode.app/Contents/Developer
sudo xcodebuild -runFirstLaunch
```

2. Add an iOS simulator runtime: Xcode > Settings > Components > pick an iOS version > download.
3. Install CocoaPods:

```bash
brew install cocoapods
pod --version
```

`pod --version` should print 1.16 or newer. If you do not use Homebrew, `sudo gem install cocoapods` works too.

4. `flutter doctor` should show **Xcode** with a checkmark.

#### Run on the simulator

No Apple account and no signing needed:

```bash
open -a Simulator
flutter run
```

Or open `ios/Runner.xcworkspace` in Xcode (always the `.xcworkspace`, never the `.xcodeproj`), pick a simulator and press Run.

To just produce the app without running it: `flutter build ios --simulator --debug`. The result is `build/ios/iphonesimulator/Runner.app`.

#### Retro game cores

The emulator cores are not in git. The app builds and runs without them, only the Retro Games feature has nothing to play. To bundle them for a **device** build, run this once before building:

```bash
./ios/game_host/fetch_cores.sh
./ios/game_host/wrap_frameworks.sh
```

This downloads prebuilt arm64 cores from the libretro buildbot, so it is for development builds on a real device. If a simulator build afterwards complains about frameworks built for iOS, delete the `*.framework` folders in `ios/game_host/cores/` and build again.

<details>
<summary><b>Advanced:</b> running on a physical iPhone or iPad</summary>

A physical device needs signing, and the app ships two entitlements Apple grants only on request, multicast and CarPlay. A normal developer account can't sign with either. To put a build on your own device, change three things in Xcode under Signing and Capabilities:

- Set the team to your own
- Change the bundle identifier, since `org.moonfin.app` isn't yours to sign
- Remove the multicast and CarPlay entitlements

Xcode writes the first two into `ios/Runner.xcodeproj/project.pbxproj`, which is tracked, so check that file before you commit and leave those edits out.

Push notifications won't work in a build like this, and Firebase logs a bundle identifier mismatch once the identifier is no longer `org.moonfin.app`. Both are expected.

Then plug the device in, trust the Mac on the device, and `flutter run` picks it up. Or run from Xcode.

</details>

<details>
<summary><b>Advanced:</b> the release IPA</summary>

`./build-ios.sh` is the release recipe and is not the way to build for local testing. Copy `build-ios.private.env.example` to `build-ios.private.env` first and edit it. That file is ignored by git.

- With the default `IOS_CODESIGN="0"` it produces `Moonfin_iOS_v<version>_unsigned.ipa` in the repo root, the same file the releases ship for sideloading with AltStore, Sideloadly and friends.
- `IOS_CODESIGN="1"` plus `IOS_EXPORT_METHOD="development"` builds a signed IPA for your own registered devices. `IOS_EXPORT_OPTIONS_PLIST` points at a custom export plist instead.
- Cores: by default the script compiles the cores from pinned sources with no JIT (`IOS_CORES_MODE=build`, slow, the App Store path). `IOS_CORES_MODE=fetch` downloads prebuilt ones instead. `IOS_CORES_FORCE=1` redoes the provisioning when cores already exist.

The `ios` job in `.github/workflows/build.yml` is the same flow on CI, plus certificate handling through `.github/actions/apple-signing`.

</details>

### macOS

Needs a Mac. Same Xcode and CocoaPods setup as iOS.

#### Build and run

```bash
flutter config --enable-macos-desktop
flutter run -d macos
flutter build macos --release
```

The release app is `build/macos/Build/Products/Release/Moonfin.app`. Double-click it or drag it into Applications.

Xcode signs it with your local development identity, or ad hoc when there is none, so it runs on your own Mac. Another Mac's Gatekeeper will refuse it, that needs Developer ID signing and notarization (see Advanced).

There is no Firebase on macOS, so there is no plist to add. The retro game cores are optional here as well and not in git. `./macos/game_host/fetch_cores.sh` downloads universal (arm64 and x86_64) cores into `macos/game_host/cores/`.

Intel Macs draw with Skia. `macos/Runner/MainFlutterWindow.swift` turns Impeller off there, because the Impeller default in Flutter 3.47 garbles text and lags on Intel GPUs. Apple silicon stays on Impeller.

<details>
<summary><b>Advanced:</b> DMG, App Store PKG and notarization</summary>

`./build-macos.sh` builds the DMG and the App Store PKG. It takes no arguments, everything is configured through environment variables, best placed in `build-macos.private.env` in the repo root (ignored by git).

| Variable | Meaning |
|---|---|
| `DEVELOPER_ID` | `Developer ID Application: Your Name (TEAMID)`. Empty means ad hoc signing, which still yields a DMG for your own use |
| `NOTARYTOOL_PROFILE` | Keychain profile created with `xcrun notarytool store-credentials`. Set it to notarize the DMG |
| `TEAM_ID` | Your team id, needed for the PKG |
| `BUILD_APPSTORE_PKG` | `0` skips the PKG |
| `EXPORT_DESTINATION` | `export` (the default) writes the PKG to disk, `upload` sends it straight to App Store Connect instead |
| `BUILD_DMG_GITHUB` | `0` skips the DMG |
| `FETCH_CORES` | `0` skips the core download |
| `CLEAN_FLUTTER` | `1` runs `flutter clean` first |
| `ASC_KEY_PATH`, `ASC_KEY_ID`, `ASC_ISSUER_ID` | App Store Connect API key, lets xcodebuild fetch profiles on a machine without an Apple ID in Xcode |

The output is `Moonfin_macOS_v<version>.dmg` in the repo root. The `macos` job in `.github/workflows/build.yml` runs this same script.

</details>

### Apple TV (tvOS)

Needs a Mac, Apple silicon recommended. Regular Flutter cannot build for Apple TV. Moonfin uses the open source [flutter-tvos](https://github.com/fluttertv/flutter-tvos) toolchain, a drop-in `flutter-tvos` command with its own engine. You use `flutter-tvos` wherever you would normally type `flutter`.

#### What to install

1. Xcode as described under iOS, plus the tvOS platform: Xcode > Settings > Components > tvOS, or `xcodebuild -downloadPlatform tvOS`. Add a tvOS simulator runtime while you are there.
2. CocoaPods as described under iOS. Most tvOS plugins come in through Swift Package Manager, which is part of Xcode, but CocoaPods still installs the rest, and it brings the `xcodeproj` Ruby gem that the wiring scripts use. Python 3 comes with the Xcode command line tools, check with `python3 --version`.
3. The toolchain, at the exact tag the releases use (`FLUTTER_TVOS_REF` at the top of `.github/workflows/build.yml`):

```bash
git clone --depth 1 --branch v3.50.4-tvos.1.14.0 https://github.com/fluttertv/flutter-tvos.git ~/flutter-tvos
export PATH="$HOME/flutter-tvos/bin:$PATH"
flutter-tvos precache
flutter-tvos doctor
```

Add the `export PATH` line to `~/.zshrc` too. Keep the clone at `~/flutter-tvos`, the helper scripts look there. If you put it elsewhere, set `FLUTTER_TVOS_ROOT` to that path.

#### Run on the Apple TV simulator

Open the simulator first: Xcode > Open Developer Tool > Simulator, then File > Open Simulator > tvOS. Then:

```bash
flutter-tvos pub get
./tvos/scripts/use_engine_slice.sh sim
flutter-tvos devices
flutter-tvos run -d <simulator id from the list above> --dart-define=MOONFIN_TVOS=true
```

`--dart-define=MOONFIN_TVOS=true` is required on every tvOS build. It is how the app knows it is on Apple TV. Without it you get the iPhone interface on the TV.

#### Run on a real Apple TV

1. Pair the Apple TV with Xcode: on the Apple TV go to Settings > Remotes and Devices > Remote App and Devices, in Xcode open Window > Devices and Simulators and pair it. Both must be on the same network.
2. Signing works like an iPhone device build: set your own team and a bundle identifier of your own in `tvos/Runner.xcodeproj`, for both the Runner target and the MoonfinTopShelf extension, and leave those edits out of your commits.
3. Swap the engine to a device slice and run:

```bash
./tvos/scripts/use_engine_slice.sh debug     # hot reload over the network
flutter-tvos run -d <apple tv> --dart-define=MOONFIN_TVOS=true

./tvos/scripts/use_engine_slice.sh release   # AOT, what users get
flutter-tvos run -d <apple tv> --release --dart-define=MOONFIN_TVOS=true
```

#### Two rules that save hours

- **Use `flutter-tvos`, not `flutter`, while working on tvOS.** Plain `flutter pub get`, `flutter analyze` or any `flutter build` rewrites `.flutter-plugins-dependencies` without the tvOS entries, and a build made from that loses its tvOS plugins. It cannot even store a login. The `tvos/Podfile` runs `tvos/scripts/restore_tvos_plugins.py` to put the entries back and stops with an error if it can't, and you can run it by hand before `cd tvos && pod install`.
- **The engine framework is not in git.** `tvos/Flutter/Flutter.framework` is ignored, and `flutter-tvos precache` leaves the simulator slice there. Run `use_engine_slice.sh` every time you switch between simulator and device.

The tvOS game cores are committed under `tvos/Frameworks/Cores/`, so unlike iOS there is nothing to fetch.

<details>
<summary><b>Advanced:</b> how the tvOS plugins are linked</summary>

The tvOS project uses Swift Package Manager for every plugin that ships a `Package.swift`, which today is `flutter_tvos`, `path_provider_tvos`, `shared_preferences_tvos` and `flutter_secure_storage_tvos`. `flutter-tvos` generates them into `FlutterGeneratedPluginSwiftPackage` under `tvos/Flutter/ephemeral/Packages/`, and `tvos/Runner.xcodeproj` references that package. The Podfile skips any plugin with a `Package.swift` so nothing is linked twice, which leaves CocoaPods installing only the plugins without one, currently just `sqflite_tvos`. AetherEngine and libass come in as Swift packages as well.

</details>

<details>
<summary><b>Advanced:</b> the unsigned tvOS IPA and the core scripts</summary>

The `tvos` job in `.github/workflows/build.yml` is the reference recipe and worth reading in full. In short:

```bash
flutter-tvos pub get
flutter-tvos build tvos --release --no-tree-shake-icons --dart-define=MOONFIN_TVOS=true
python3 tvos/scripts/restore_tvos_plugins.py
(cd tvos && pod install)
# copy build/tvos/**/Release-appletvos/Runner.app/flutter_assets to tvos/Flutter/flutter_assets
xcodebuild -workspace tvos/Runner.xcworkspace -scheme Runner -configuration Release \
  -sdk appletvos -derivedDataPath /tmp/moonfin-dd \
  CODE_SIGNING_ALLOWED=NO CODE_SIGN_IDENTITY="" build
```

The resulting `Runner.app` goes into a `Payload/` folder and is zipped as `Moonfin_tvOS_v<version>_unsigned.ipa`. The workflow also checks that `flutter_assets/fonts/MaterialIcons-Regular.otf` and `AssetManifest.bin` made it into the app, which is the usual thing to go wrong.

Core scripts under `tvos/scripts/cores/`, needed only when the bundled cores change:

- `fetch_cores.sh` downloads prebuilt tvOS cores for development.
- `build_cores.sh` builds them from pinned sources, interpreter only, for the App Store.
- `wrap_frameworks.sh` turns the staged dylibs into frameworks and refuses any core that links the JIT toggle.
- `tvos/scripts/wire_tvos_cores.rb` re-embeds the frameworks in the Xcode project, and `wire_tvos_player.rb` re-adds the native player sources after files are added or removed under `tvos/Runner/Playback`.

The core list has to match `appleBundledCores` in `lib/util/game_cores.dart`, and `game_cores_test.dart` fails when they drift.

</details>

### Windows

Needs Windows 10 or 11. An ARM64 PC builds the ARM64 app, an x64 PC builds the x64 app, there is no cross-building.

#### What to install

1. [Git for Windows](https://git-scm.com/download/win) with the default options.
2. Turn on Developer Mode: Settings > System > For developers > Developer Mode. Flutter needs it to create symlinks for plugins. `start ms-settings:developers` opens that page.
3. [Visual Studio 2022 Community](https://visualstudio.microsoft.com/downloads/). In the installer tick the workload **Desktop development with C++**. On an ARM64 PC also open Individual components and tick **MSVC v143 - VS 2022 C++ ARM64/ARM64EC build tools (Latest)**. Visual Studio Code is a different product and does not count.
4. Flutter as in Step 1, extracted to `C:\flutter`. Open a **new** PowerShell window and run:

```powershell
flutter config --enable-windows-desktop
flutter doctor
```

`flutter doctor` should show **Visual Studio - develop Windows apps** with a checkmark.

5. libarchive through vcpkg. One plugin needs it and the build stops with **libarchive not found for Windows plugin** without it:

```powershell
git clone https://github.com/microsoft/vcpkg C:\vcpkg
C:\vcpkg\bootstrap-vcpkg.bat
C:\vcpkg\vcpkg install libarchive:x64-windows
[Environment]::SetEnvironmentVariable('VCPKG_ROOT', 'C:\vcpkg', 'User')
```

On an ARM64 PC use `libarchive:arm64-windows`. Close and reopen the terminal so `VCPKG_ROOT` is visible. If you only ever use `build-windows.ps1` you can skip this step, that script sets vcpkg up on its own.

#### Build and run

Use PowerShell or cmd for Flutter commands, not Git Bash.

```powershell
flutter run -d windows
flutter build windows --release
```

The release build is the folder `build\windows\x64\runner\Release\` (`build\windows\arm64\runner\Release\` on ARM64). Run `moonfin.exe` from there. The whole folder is the app, move or zip it as one piece. libmpv and the rest of the video stack are downloaded by `flutter pub get`. A plain `flutter build windows` folder does rely on the Visual C++ runtime being installed on the machine that runs it. `build-windows.ps1` copies the runtime DLLs from your Visual Studio install next to `moonfin.exe`, so its builds start without the redistributable.

The runner turns Impeller off in `windows/runner/main.cpp`, so Windows draws with Skia. Impeller, the Flutter 3.47 desktop default, made library scrolling lag.

Keep the checkout close to the drive root, for example `C:\src\Moonfin-Core`. Deep paths hit the Windows path length limit during the build.

<details>
<summary><b>Advanced:</b> the installer, ARM64 and MSIX</summary>

1. Install Inno Setup 6: `winget install JRSoftware.InnoSetup` (or `choco install innosetup`).
2. If PowerShell refuses to run scripts: `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`.
3. Run the script:

```powershell
.\build-windows.ps1                       # x64 PC, produces Moonfin_Windows_v<version>.exe
.\build-windows.ps1 -Architecture arm64   # ARM64 PC, produces Moonfin_WindowsARM64_v<version>.exe
```

The script finds or bootstraps vcpkg (into a `vcpkg` folder inside the repo when none is installed), installs libarchive for the target architecture, checks the Flutter version, builds with `--dart-define=DISTRIBUTION_CHANNEL=windows` and compiles the Inno Setup installer into the repo root.

Release installers are signed through SignPath on CI. A local installer is unsigned and SmartScreen will warn about it.

`.\build-windows.ps1 -Store` (add `-Architecture arm64` for ARM64) builds the Microsoft Store package instead of the installer: `MoonfinStore_Windows_v<version>.msix` or `MoonfinStore_WindowsARM64_v<version>.msix` in the repo root. It builds with `DISTRIBUTION_CHANNEL=msstore`, which turns the in-app updater off, and packs the Release folder with `dart run msix:create --store` using the `msix_config` block in `pubspec.yaml`. That way the vcpkg and Visual C++ runtime DLLs come along, which msix's own build would leave out. The package is unsigned, since the Store signs it, so it only installs through the Store. CI builds both on tags and manual runs and keeps them as workflow artifacts rather than release assets. In the packaged app `moonfin://` comes from `protocol_activation` in `msix_config`, because registry writes from a packaged app land in a private hive.

</details>

### Linux

Builds on x86_64 and aarch64. The releases are built on Ubuntu 24.04 for both, so they need glibc 2.38 or newer.

#### What to install

Debian and Ubuntu:

```bash
sudo apt-get install -y clang cmake ninja-build pkg-config \
  libgtk-3-dev libglib2.0-dev libwebkit2gtk-4.1-dev \
  libmpv-dev libepoxy-dev libsecret-1-dev libasound2-dev libarchive-dev
```

Fedora:

```bash
sudo dnf install -y clang cmake ninja-build pkgconf-pkg-config \
  gtk3-devel glib2-devel webkit2gtk4.1-devel \
  mpv-libs-devel libepoxy-devel libsecret-devel alsa-lib-devel libarchive-devel
```

Arch:

```bash
sudo pacman -S --needed clang cmake ninja pkgconf \
  gtk3 glib2 webkit2gtk-4.1 mpv libepoxy libsecret alsa-lib libarchive
```

What each one is for, in case your distro names them differently:

| Library | Used by |
|---|---|
| GTK 3, GLib | Flutter itself |
| webkit2gtk 4.1 (4.2 and 4.3 also work) | In-app web views |
| libmpv, libepoxy | Video playback |
| libsecret | Credential storage |
| ALSA | Volume control |
| libarchive | Comic and archive extraction |

Then:

```bash
flutter config --enable-linux-desktop
flutter doctor
```

`flutter doctor` should show **Linux toolchain** with a checkmark. The first build downloads a few prebuilt pieces (SQLite, pdfium, mimalloc), so it needs internet.

#### Build and run

```bash
flutter run -d linux
flutter build linux --release
```

The release build is the folder `build/linux/x64/release/bundle/` (`arm64` on aarch64). Run `bundle/moonfin`. The bundle folder is the app, move it as a whole. libmpv must be installed on any machine that runs it. The release packages bundle it, a plain `flutter build linux` does not.

The runner turns Impeller off in `linux/runner/my_application.cc`, so Linux draws with Skia. Impeller, the Flutter 3.47 desktop default, kept the GPU busy while idle and made Home and library scrolling lag.

Things that bite:

- **After installing a missing package, delete `build/linux` before retrying.** CMake caches the failed lookup and keeps failing with the same message.
- **`pkg_check_modules: gtk+-3.0 not found` while the dev package is installed** means `pkg-config` is not looking in the system directories. `pkg-config --modversion gtk+-3.0` must print a version. Homebrew on Linux shadowing the system `pkg-config` is the usual cause.
- **Black screen right after start** on a minimal system: install `xdg-user-dirs`. The app cannot find its data directory without it.
- **Immutable distros** (Silverblue, Kinoite, Bazzite): the easy path is a `distrobox` or `toolbox` container with the Fedora package list above and Flutter installed inside it. Building on the host works but needs the mpv and ALSA headers placed by hand.

<details>
<summary><b>Advanced:</b> AppImage, deb, rpm, Flatpak, Snap and tarball</summary>

```bash
./build-linux.sh            # every format the installed tools allow
./build-linux.sh appimage   # or tarball, deb, rpm, snap, flatpak
```

Extra tools per format. A missing tool skips that format with a message instead of failing:

| Format | Needs |
|---|---|
| AppImage | `appimagetool` on PATH, `zsync` for the embedded update info, `patchelf`, and `libfuse2` to run the result |
| deb | `dpkg-deb` |
| rpm | `rpm` / `rpmbuild` |
| Flatpak | `flatpak` and `flatpak-builder`. The script installs the GNOME 50 runtime and SDK from Flathub into your user installation |
| Snap | `snapcraft`, Ubuntu only. The base is picked from your Ubuntu release |
| tarball | Nothing extra |

Output files are `Moonfin_Linux_v<version>.<ext>` in the repo root, `Moonfin_LinuxARM64_...` on aarch64. The AppImage bundles libmpv and everything it pulls in, so it runs on systems without mpv installed.

libva is the exception, since it has to match the system's VA drivers. The script puts it in `lib/libva`, and the AppImage and tarball launchers only add that folder when the system is missing part of libva. The deb depends on the system's libva packages, the rpm lets rpm require them, and the Flatpak uses the runtime's.

The release packages bundle mpv 0.42 in place of the distro's. CI builds it with `scripts/ci/build-libmpv-linux.sh`, which needs the build dependencies of mpv and libplacebo plus `libdisplay-info-dev`, and hands it to the script through `MOONFIN_LIBMPV_DIR`. To do the same locally:

```bash
scripts/ci/build-libmpv-linux.sh "$PWD/build/libmpv"
MOONFIN_LIBMPV_DIR="$PWD/build/libmpv/lib" ./build-linux.sh
```

Without `MOONFIN_LIBMPV_DIR` the script bundles your distro's libmpv.

The script builds with `--dart-define=DISTRIBUTION_CHANNEL=linux`. The AUR package uses `linux_aur`, which turns the in-app updater off. If `flutter build linux` fails on the pdfium download, the script purges that cache and retries on its own.

</details>

### Web

Any host. Install Chrome for the debug loop.

```bash
flutter run -d chrome
flutter build web --wasm --release --base-href "/Moonfin/Web/"
```

The output is `build/web`. The web app is served by the [Moonbase server plugin](https://github.com/Moonfin-Client/Plugin) at `/Moonfin/Web/` on Jellyfin and Emby, which is why the base href is fixed.

`./build-web-plugin.sh` builds once and syncs the result into a Plugin checkout next to this repo (`../Plugin/Jellyfin/frontend` and `../Plugin/Emby/web`). Pass one or more target folders to sync somewhere else, `-h` shows the options.

After bumping `drift` or `sqlite3` in `pubspec.yaml`, run `scripts/regen-web-assets.sh` to regenerate `web/sqlite3.wasm` and `web/drift_worker.js`.

## Checks before a pull request

```bash
flutter analyze
flutter test
```

- Do not run `dart format` over whole files. The repo is not format-clean and it churns hundreds of unrelated lines. Format only the lines you touched.
- Three generated files are committed: `lib/data/database/offline_database.g.dart` and the two Seerr model files next to `seerr_models.dart`. After changing their sources run `dart run build_runner build --delete-conflicting-outputs` and commit the result.
- Translations: edit `lib/l10n/app_en.arb` only, then run `flutter gen-l10n`. Every other language comes from Weblate, see [Development](Development).
- Try the change on at least one real platform.

CI runs the same checks on every pull request, for the app and for several of the packages under `packages/`, such as `server_core`, `server_jellyfin` and `server_emby`. Only analyzer errors fail it, since the tree carries some long-standing infos and warnings. Every failing test does.

## Advanced reference

### Build flags

Everything below is passed as `--dart-define=NAME=value`. A local build can leave all of them out except `MOONFIN_TVOS` on Apple TV.

| Flag | Values | Effect |
|---|---|---|
| `DISTRIBUTION_CHANNEL` | `apk`, `aab`, `ios_signed`, `ios_unsigned`, `macos_dmg`, `macos_pkg`, `windows`, `linux`, `linux_aur` | Tells the app how it was distributed, which drives the in-app update check. Unset means unknown |
| `MOONFIN_FORCE_TV` | `true` | Forces the TV interface on Android, for trying it on a phone or emulator. Release builds don't set it |
| `MOONFIN_TVOS` | `true` | Marks an Apple TV build. Required on every tvOS build |

### Version numbers

| Where | Feeds |
|---|---|
| `version: x.y.z+build` in `pubspec.yaml` | Every platform, including Android TV and the Store MSIX |

### Vendored packages and patches

`dependency_overrides` in `pubspec.yaml` swaps a few packages for forks: `media_kit_video`, `media_kit_libs_windows_video` and `background_downloader` come from GitHub at pinned commits, while `media_kit_libs_android_video` (as `media_kit_libs_android_video_full`), `flutter_inappwebview_windows` and `gamepads_linux` live under `packages/`. The rest of that block pins versions. The comment above each fork says what it changes and when it can go, and the vendored packages carry their reasoning inline at the changed code, so on an upgrade you re-vendor the matching release and diff those files against it. `flutter pub get` handles all of it, there is nothing to run by hand.

### CI as the reference recipe

`.github/workflows/build.yml` builds every platform on every release tag and on every pull request to `main`. `FLUTTER_VERSION` and `FLUTTER_TVOS_REF` at the top are the versions to match. When a build works there and not on your machine, diff your setup against that job.

| Job | Runner |
|---|---|
| android | ubuntu-26.04, Temurin JDK 17 |
| ios | xcode-27 with Xcode 27.2 |
| macos, tvos | macos-26 with Xcode 26.3 |
| windows, windows-arm64 | windows-latest, windows-11-arm |
| linux | ubuntu-24.04 (x64), ubuntu-24.04-arm (ARM64) |
| tests, in `checks.yml` | ubuntu-26.04, runs the analyzer and every test suite |

On a pull request, a bot comment lists how each platform build and the tests went, and it's rewritten in place on every new commit.

### Signing on CI

Android uses the keystore files described above, fed from repository secrets. iOS, macOS and tvOS go through `.github/actions/apple-signing` with a distribution certificate and an App Store Connect API key. Windows installers are signed through SignPath after the build. A manual run of the workflow can send the Apple builds to TestFlight instead of keeping them as artifacts, and then skips every other platform.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Android: `You must specify a --flavor option` or the build lists product flavors | Add `--flavor mobile` |
| Android: `Java heap space`, Gradle daemon disappears | Lower `-Xmx8G` in `android/gradle.properties` |
| Android: `sdkmanager not found`, licenses not accepted | Install Android SDK Command-line Tools in the SDK Manager, then `flutter doctor --android-licenses` |
| Android: `INSTALL_FAILED_UPDATE_INCOMPATIBLE` | The installed app has a different signing key. Uninstall it first |
| Android: NDK or CMake version errors | Install exactly NDK 28.2.13676358 and CMake 3.22.1 in the SDK Manager |
| iOS: `Unable to find a destination` or `iOS N is not installed` | Download the runtime in Xcode > Settings > Components |
| iOS or macOS: `CocoaPods not installed` although it is | `pod --version` must work in the same terminal. Reinstall with `brew install cocoapods` |
| iOS: `Signing for "Runner" requires a development team` | Simulator: pick a simulator device. Device: see the iOS Advanced block |
| iOS or macOS: `No such module Flutter` in Xcode | Run `flutter build ios` or `flutter build macos` once from the terminal, then open the `.xcworkspace` |
| tvOS: `moonfin: no tvos plugins to install` | `flutter-tvos pub get`, then `python3 tvos/scripts/restore_tvos_plugins.py`, then `pod install` in `tvos/` |
| tvOS: `engine slice ... not found` | `flutter-tvos precache --force`, then `use_engine_slice.sh` again |
| tvOS: the app runs but looks like the iPhone app | You forgot `--dart-define=MOONFIN_TVOS=true` |
| Windows: `Building with plugins requires symlink support` | Turn on Developer Mode |
| Windows: `libarchive not found for Windows plugin` | `vcpkg install libarchive:x64-windows`, set `VCPKG_ROOT`, open a new terminal |
| Windows: `Unable to find suitable Visual Studio toolchain` | Install the Desktop development with C++ workload, run `flutter doctor` |
| Linux: `pkg_check_modules ... gtk+-3.0 not found` | Install the GTK dev package, check `pkg-config --modversion gtk+-3.0`, delete `build/linux` |
| Linux: `Could NOT find ALSA` | Install `libasound2-dev` or `alsa-lib-devel`, delete `build/linux` |
| Linux: window opens black | Install `xdg-user-dirs` |
| Any platform: odd errors after changing Flutter versions or machines | `flutter clean && flutter pub get` |
