# Building from Source

For pre-built packages instead, see [Installation](Installation).

## Required toolchain versions

- Flutter SDK: stable channel, 3.41+
- Dart SDK: 3.11+ (see `environment.sdk` in `pubspec.yaml`)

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
