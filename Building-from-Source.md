# Building from Source

For pre-built packages instead, see [Installation](Installation).

## Required toolchain versions

- Flutter SDK: stable channel, 3.47+
- Dart SDK: 3.13+ (see `environment.sdk` in `pubspec.yaml`)

## Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install)
- [Git](https://git-scm.com/)

## Quick start

```bash
git clone https://github.com/Moonfin-Client/Moonfin-Core.git
cd Moonfin-Core
flutter pub get
```

## Local testing build commands

Use these commands for contributor and local testing builds.

### Android
```bash
flutter build apk --release
```

### iOS (on macOS)
```bash
flutter build ios --debug
```

The simulator needs no signing at all, so open `ios/Runner.xcworkspace` in
Xcode or run `flutter run` and it builds as it is.

A physical device does need signing, and the app ships two entitlements Apple
grants only on request, multicast and CarPlay. A normal developer account
cannot sign with either. To put a build on your own device you have to change
three things in Xcode under Signing and Capabilities:

- set the team to your own
- change the bundle identifier, since `org.moonfin.app` is not yours to sign
- remove the multicast and CarPlay entitlements

Xcode writes the first two into `ios/Runner.xcodeproj/project.pbxproj`, which
is tracked, so check that file before you commit and leave those edits out.

Push notifications will not work in a build like this, and Firebase logs a
bundle identifier mismatch once the identifier is no longer `org.moonfin.app`.
Both are expected.

`build-ios.sh` builds the signed releases and is not the way to build for
local testing.

### Linux
```bash
flutter build linux --release
```

### macOS
```bash
flutter build macos --release
```

### Windows
```powershell
flutter build windows --release
```

## Tizen (Samsung TV)

Tizen needs the `flutter-tizen` wrapper, Tizen Studio, and a signing profile. The full toolchain setup and the `build-tizen.sh` invocation are on [Installation](Installation#tizen-samsung-tv-experimental).
