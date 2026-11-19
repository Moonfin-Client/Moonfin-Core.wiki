# Retro Games

Moonfin can browse and play retro game libraries from your server, right inside the app, with gamepad support and save states that follow you between devices.

This page covers the client side. The games themselves, their cores, box art, and BIOS files are hosted by the [Moonbase server plugin](https://github.com/Moonfin-Client/Plugin), so set that up first.

## Words you'll see

- **ROM**: the game file itself, one per game. You put these on the server.
- **Core**: the emulator for one system, for example snes9x runs Super Nintendo games. You need one core per system you want to play.
- **BIOS**: a firmware file some systems need on top of the core, PlayStation being the common one. It lives on the server next to the games.
- **Save state**: a snapshot of a game at an exact moment that you can jump back to, separate from the game's own save.
- **Native emulator and EmulatorJS**: the two engines Moonfin can play through. Native runs inside the app and is faster. EmulatorJS runs in a built-in web page and covers systems the native engine can't on your device.

## What you need

1. **The Moonbase server plugin** installed on your Jellyfin or Emby server, or Moonbase for Plex running next to your Plex server. Without it, no game libraries appear in Moonfin. On Plex a game library is a Plex library your admin sets up for games, see the [server guide](https://github.com/Moonfin-Client/Plugin/wiki/Retro-Games#on-plex). Silo servers don't have retro games, even with Moonbase for Silo.
2. **A game library on the server.** Put your ROMs there, organized by system, one folder per system.
3. **A core for each system you want to play** (see [Cores](#cores) below).

Once the plugin and a library are in place, game libraries show up automatically on the Home screen and in navigation, marked with a gamepad icon. With Moonbase 3.1.1, their Home rows show each game's box art in its real shape, with a clean name, a description and an in-game backdrop.

<details>
<summary><b>Advanced:</b> how libraries are detected</summary>

Moonfin shows any library the plugin reports as a game library. If you have not flagged one in the plugin, it also auto-detects a Mixed Content library whose name contains `game`, `rom`, or `emulat`.

</details>

## Playing a game

1. Open a game library, pick a system, then pick a game.
2. The detail screen leads with an in-game snapshot, with the year, genre and players under the title, a line saying whether the server has a save for you, and a facts grid that includes whether the game needs a **BIOS**.
3. Press **Play**, or **Continue** when a save was found. **Start fresh**, beside it, starts over instead.

During play, hold **Start + Select** (or the equivalent on your input device) to open the in-game menu: Resume, Save state, Load state, Restart, Fast-forward, per-core Emulator settings, and Exit. On phones and tablets it also has a **Game orientation** item for switching between landscape and portrait while you play. Save states are written back to the server when you change them and when you exit, so they follow you to your other devices. Emulator settings you change from that menu are saved on the server too, but for that game on that device only, because a frame skip or color depth that suits a fast box can make a slower one worse.

If a native core won't start, the error screen offers **Emulator settings** and **Try again** where the core's settings can be read, so a setting that broke it can be changed or reset without launching the game.

On Android, the detail screen of a game that plays through a native core also has a **Hardware rendering** switch, marked experimental. It's on by default and lets cores that draw with the GPU, Nintendo 64 being the main one, render through it. That's what makes N64 playable on a strong box like an Nvidia Shield or a Fire TV Cube. Turning it off only helps if hardware rendering misbehaves on your device, and cores that can only render in hardware won't start without it. The switch applies to every game, not just the one you're looking at.

## RomM accounts

When a server admin backs a game library with RomM through the Moonbase plugin, the game library gets a **RomM account** button. It shows a code to approve in RomM, with an **Open RomM** button on phones and computers and a QR code on TV. Once it's linked you browse with your own RomM account, and saves for RomM games go to it, so progress carries over to and from RomM's own player. This needs plugin 2.5.0.

## Platform support

| Platform | Browse library | Play games |
|---|---|---|
| Android / Android TV | Yes | Yes |
| Windows, macOS, Linux | Yes | Yes |
| iOS | Yes | Yes |
| Apple TV (tvOS) | Yes | Yes |
| Web | Yes | Yes, through EmulatorJS |

PSP games in the web app need cross-origin isolation, which the page only gets when the whole web app is isolated. On a Jellyfin server, an admin turns on **Isolate the web app for PSP games** in the Moonbase plugin settings, on the Games tab, and then you reload Moonfin Web. Once it's on, anything cross-origin that was added to the web client has to allow isolation too. The Emby plugin doesn't have this option.

<details>
<summary><b>Advanced:</b> the two emulator backends</summary>

Moonfin has two emulator backends and picks the right one per system automatically:

- **Native libretro** (default) renders directly in the app for the best performance. Controlled by the **Native Emulation** toggle in Settings > Playback > Games, which only shows where both backends exist.
- **EmulatorJS** runs the game in an embedded web player, served by the Moonbase plugin, for systems the native backend doesn't cover on your platform.

Where a game has more than one way to run, the core button on its detail screen picks which one that game uses, a **Native core** or **EmulatorJS (WebView)**.

</details>

## Cores

- **Android, Windows, and Linux** download cores on demand. Open **Settings > Playback > Emulator Cores** and download the systems you want.
- **macOS** ships every core in the app bundle, so there is nothing to download.
- **iOS and Apple TV** ship with a fixed set of six bundled cores and can't download more, because the App Store forbids downloading executable code.
- Each downloaded core has a settings button next to it that opens that system's emulator settings without starting a game. They're what a game on that core starts with until it has settings of its own from the in-game menu. On Android you can change them there before you launch anything. Windows and Linux can't read them yet, but they still get **Reset to defaults**, which clears what was saved.

### Which systems can I play?

The cores below are the ones Moonfin knows about. Android, Windows and Linux list them under Settings > Playback > **Emulator Cores** and download each on request. macOS ships all of them. iPhone and Apple TV ship the six marked with a tick and can't add more.

| System | Core | iPhone and Apple TV |
|---|---|---|
| NES | fceumm | Yes |
| Super Nintendo | snes9x | Yes |
| Game Boy and Game Boy Color | gambatte | Yes |
| Game Boy Advance | mgba | Yes |
| Sega Genesis / Mega Drive, Master System, Game Gear | genesis_plus_gx | Yes |
| PlayStation 1 | pcsx_rearmed | Yes |
| Nintendo 64 | mupen64plus_next | No |
| PSP | ppsspp | No |
| Nintendo DS | melonds | No |
| PC Engine / TurboGrafx-16 | mednafen_pce_fast | No |
| Atari 2600 | stella | No |
| Atari 7800 | prosystem | No |
| Atari Lynx | handy | No |
| WonderSwan | mednafen_wswan | No |
| Neo Geo Pocket | mednafen_ngp | No |
| Virtual Boy | mednafen_vb | No |
| Arcade | FBNeo | No, see below |

N64, PSP and Nintendo DS need just-in-time compilation, which only Android and desktop allow. The list inside the app is always the current one if this table falls behind.

## Controls

Input works across every play-capable platform:

- Hardware gamepads (Android, desktop, and browser Gamepad API)
- Keyboard, mapped to a RetroPad layout
- On-screen touch controls on phones and tablets, laid out for each console, with analog sticks for PS1, N64 and PSP, the N64 C buttons and Z, L2 and R2, and the DS lower touchscreen
- The Siri remote on Apple TV

On phones and tablets, Settings > Playback > Games > **Game orientation** picks Landscape, Portrait or Auto.

On Android and desktop you can remap a controller. The remapping screen reads the actual controller you press, so you bind each button by pressing the one you want. A remapped pad can never lock you out of the pause menu, because menus always fall back to the default layout.

Remapped buttons are saved for that game and that controller, so your other games keep their layouts. The reset row on the mapping screen says whether the buttons in use were set up for this game only or for every game, and resetting puts only this game and this controller back on the default layout.

<details>
<summary><b>Advanced:</b> input details</summary>

- Android gameplay runs its input through a dedicated low-latency path instead of the app's normal input handling.
- Analog sticks and triggers work during native gameplay, and an infrared or TV remote can play as well.
- **Multiple players:** several controllers can play the same game. Each pad is assigned a player port, and a pad that drops and reconnects reclaims the port it had.
- **Controller test panel:** the mapping screen has a read-only panel showing live stick positions and button presses, so you can see what the app receives from a pad. It's the first place to look when a controller behaves oddly.

</details>

## Save states and downloads

- **Save states** are stored on the server per user and sync between your devices.
- **Battery saves**, the game's own save, sync the same way on both the native player and EmulatorJS. A save that never reached the server is uploaded the next time you play instead of being overwritten.
- **BIOS files** are served by the server per game where a system needs one.
- ROMs can be downloaded for offline access from the same screens used for other media. Manage them under Settings > Playback > **Downloaded Games**.

`.zip` ROM archives work on every server. `.7z` archives work on Jellyfin with plugin 2.5.0 or newer, on Emby with Moonbase 3.1.0 or newer, and on Plex. Moonbase unpacks them and sends the client the raw ROM, so no archive handling happens on your device. PlayStation games are the exception. A disc can be a `.cue` plus several `.bin` tracks, so the player gets the whole set as a `.zip` and unpacks it on your device. With plugin 2.5.0, a loose `.cue` and its `.bin` tracks in a PlayStation folder show up as one game, and a zipped or `.7z` disc over 512 MB no longer fails with a 413 error. `.pbp` games open in EmulatorJS.

## Limitations

- **Web** plays through EmulatorJS only, since a browser has no native core to load. PSP needs the isolation setting described under [Platform support](#platform-support).
- **Linux** plays through the native backend only, because there's no embedded web view for EmulatorJS there.
- **iOS and Apple TV** are limited to the six bundled cores.
- **N64, PSP, and Nintendo DS** need just-in-time compilation, which is only available on Android and desktop.

<details>
<summary><b>Advanced:</b> why arcade is limited on Apple platforms</summary>

Arcade runs on FBNeo natively on Android and desktop, and through EmulatorJS on iOS and web. It's deliberately left out of the iOS and Apple TV bundles, because the FBNeo license asks that frontends not redistribute the core. Apple TV has no web view, so there's no arcade path there at all.

</details>

## Disclaimer

Moonfin does not provide or distribute games or BIOS files. Both come from a library you assemble on your own server, and you are responsible for holding the rights to anything you put there. Moonfin only plays files you already have, the same way it plays your films and music.

System names such as NES, SNES, Nintendo 64, Game Boy, Nintendo DS, Genesis, PlayStation, Atari, Neo Geo and WonderSwan are trademarks of their respective owners. They appear here only to describe which formats the emulator cores can read, and imply no affiliation with, sponsorship by, or endorsement from those companies. The cores themselves are third-party open-source projects, credited on the licenses screen in the app.
