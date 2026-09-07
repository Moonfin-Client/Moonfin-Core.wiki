# Building from Source

For pre-built packages instead, see [Installation](Installation).

## What you need

- [Flutter SDK](https://docs.flutter.dev/get-started/install), stable channel, 3.47 or newer
- Dart SDK 3.13 or newer (comes with Flutter, see `environment.sdk` in `pubspec.yaml`)
- [Git](https://git-scm.com/)

## Quick start

```bash
git clone https://github.com/Moonfin-Client/Moonfin-Core.git
cd Moonfin-Core
flutter pub get
```

## Local testing builds

Use these commands for contributor and local testing builds.

| Platform | Command |
|---|---|
| Android | `flutter build apk --release` |
| iOS | `flutter build ios --debug` (see the notes below) |
| Linux | `flutter build linux --release` |
| macOS | `flutter build macos --release` |
| Windows | `flutter build windows --release` |

## iOS notes

The simulator needs no signing at all. Open `ios/Runner.xcworkspace` in Xcode or run `flutter run` and it builds as it is.

<details>
<summary><b>Advanced:</b> running on a physical iOS device</summary>

A physical device needs signing, and the app ships two entitlements Apple grants only on request, multicast and CarPlay. A normal developer account can't sign with either. To put a build on your own device, change three things in Xcode under Signing and Capabilities:

- Set the team to your own
- Change the bundle identifier, since `org.moonfin.app` isn't yours to sign
- Remove the multicast and CarPlay entitlements

Xcode writes the first two into `ios/Runner.xcodeproj/project.pbxproj`, which is tracked, so check that file before you commit and leave those edits out.

Push notifications won't work in a build like this, and Firebase logs a bundle identifier mismatch once the identifier is no longer `org.moonfin.app`. Both are expected.

`build-ios.sh` builds the signed releases and isn't the way to build for local testing.

</details>
