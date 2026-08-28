# Retro Games

Moonfin can browse and play retro game libraries from your server, right inside the app, with gamepad support and save states that sync across devices. This page covers the client side. The games themselves, their cores, box art, and BIOS files are hosted by the [Moonbase server plugin](https://github.com/Moonfin-Client/Plugin), so that has to be set up first.

## What you need

1. **The Moonbase server plugin** installed on your Jellyfin or Emby server. Without it, no game libraries appear in Moonfin.
2. **A game library on the server.** Moonfin shows any library the plugin reports as a game library. If you have not flagged one, it also auto-detects a **Mixed Content** library whose name contains `game`, `rom`, or `emulat`. Put your ROMs there, organized by system.
3. **A core for each system you want to play** (see [Cores](#cores) below).

Once the plugin and a library are in place, game libraries show up automatically on the Home screen and in navigation, marked with a gamepad icon.

## Playing a game

1. Open a game library, pick a system, then pick a game.
2. The detail screen shows box art, metadata (genre, year, players, developer, region), and pills for whether a **BIOS** and a **saved state** are present.
3. Press **Play** to start fresh, **Continue** to resume from your last save state, or **Restart**.

During play, hold **Start + Select** (or the equivalent on your input device) to open the in-game menu: Resume, Save state, Load state, Restart, Fast-forward, per-core Emulator settings, and Exit. Save states and core options are written back to the server when you change them and when you exit, so they follow you to your other devices.

## Platform support

| Platform | Browse library | Play games |
|---|---|---|
| Android / Android TV | Yes | Yes |
| Windows, macOS, Linux | Yes | Yes |
| iOS | Yes | Yes |
| Apple TV (tvOS) | Yes | Yes |
| Web | Yes | No |
| Tizen (Samsung TV) | Yes | No |

On web and Samsung TV you can browse a game library but not launch a game.

### Playback backend

Moonfin has two emulator backends and picks the right one per system automatically:

- **Native libretro** (default) renders directly in the app for the best performance. Controlled by the **Use native emulator** toggle in **Settings > Playback**.
- **EmulatorJS** runs the game in an embedded web player, served by the Moonbase plugin, for systems the native backend does not cover on your platform.

## Cores

- **Android, Windows, and Linux** download cores on demand. Open **Settings > Playback > Emulator Cores** and download the systems you want.
- **macOS** ships every core in the app bundle, so there is nothing to download.
- **iOS and Apple TV** ship with a fixed set of six bundled cores and cannot download more, because the App Store forbids downloading executable code.
- Each core has a **Reset** button next to it. If a setting change stops a core from starting, resetting clears its saved emulator settings so the next load falls back to the defaults.

## Controls

Input works across every play-capable platform:

- Hardware gamepads (Android, desktop, and browser Gamepad API)
- Keyboard, mapped to a RetroPad layout
- An on-screen touch pad on phones and tablets
- The Siri remote on Apple TV

On **Android and desktop** you can remap a controller. The remapping screen reads the actual controller you press, so you bind each RetroPad button by pressing the one you want rather than picking from a list. Bindings are one to one, and menus always fall back to the default layout, so a remapped pad can never lock you out of the pause menu. Android gameplay also runs its input through a dedicated low latency path instead of the app's normal input handling.

Analog sticks and triggers work during native gameplay on those platforms, and an infrared or TV remote can play as well, rather than being held back until a real controller shows up.

### Multiple players

Several controllers can play the same game. Each pad is assigned a player port, and a pad that drops and reconnects reclaims the port it had rather than being pushed to the back.

### Controller test panel

The mapping screen has a read-only test panel showing live stick positions and button presses, so you can see exactly what the app is receiving from a pad before binding anything to it. It's the first place to look when a controller behaves oddly.

## Save states and downloads

- **Save states** are stored on the server per user and sync between your devices.
- **BIOS files** are served by the server per game where a system needs one.
- ROMs can be downloaded for offline access from the same screens used for other media. Manage them under the downloaded games list in Settings.

## Limitations

- **Web** plays through EmulatorJS only, since a browser has no native core to load.
- **Linux** plays through the native backend only, because there is no embedded web view for EmulatorJS there.
- **Samsung TV** can browse but not play.
- **iOS and Apple TV** are limited to the six bundled cores.
- **Arcade** runs on FBNeo natively on Android and desktop, and through EmulatorJS on iOS and web. It is deliberately left out of the iOS and Apple TV bundles, because the FBNeo license asks that frontends not redistribute the core, and since Apple TV has no web view there is no arcade path there at all.
- **N64, PSP, and Nintendo DS** need just-in-time compilation, which is only available on Android and desktop.

`.zip` and `.7z` ROM archives both work: the Moonbase server plugin unpacks them and sends the client the raw ROM, so no archive handling happens on your device.
