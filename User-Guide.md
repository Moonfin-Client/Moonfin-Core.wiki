# User Guide

How to use Moonfin day to day: the player on touch, remote and keyboard, casting, requests, downloads, and making the app look the way you want. For the first-time setup see [Getting Started](Getting-Started).

Every setting mentioned here can also be found by typing its name into the search box at the top of Settings.

## The player

### On a phone or tablet

| Do this | What happens |
|---|---|
| Tap the video | Show or hide the controls |
| Double tap the **right** half | Skip forward (30 seconds by default) |
| Double tap the **left** half | Skip back (10 seconds by default) |
| Slide up or down on the **left** half | Screen brightness |
| Slide up or down on the **right** half | Volume |
| Tap the lock icon | Lock the controls so a stray touch does nothing. Long press the lock to unlock |

The skip amounts are under Playback & SyncPlay > Video Playback Preferences > **Skip Forward Length** and **Skip Back Length**. The swipes can be turned off there too (**Volume and Brightness Swipes**).

### With a TV remote

| Button | What happens |
|---|---|
| Left / Right | Skip back or forward by the skip length. Keep pressing and the jumps get bigger. Hold to scrub with a preview of where you'll land |
| Up / Down | Show the controls and focus the progress bar |
| OK / Select | Play or pause when the controls are hidden, otherwise activates the highlighted button |
| Play/Pause | Play or pause |
| Rewind / Fast forward | Skip back or forward |
| Hold **Pause** (remotes with a separate pause button) | Play at 2x speed while held, back to normal on release |
| Next / Previous track | Next or previous episode in the queue |
| Back | Hide the controls first, then leave the player |
| Menu (Apple TV) | Same as Back |

### On a computer keyboard

| Key | Action |
|---|---|
| Space or K | Play or pause |
| Left Arrow or J | Skip back (default 10 seconds) |
| Right Arrow or L | Skip forward (default 30 seconds) |
| Up / Down Arrow | Volume up or down |
| M | Mute or unmute |
| F | Toggle fullscreen |
| C | Subtitles off, or put the last track back on. With nothing to put back, the subtitle picker opens |
| I | Show the stream information overlay (codec, bitrate, resolution) |
| Shift+I | mpv statistics, on Windows and Linux |
| , and . | Step the playback speed down or up |
| H | Exit playback |
| Escape | Exit fullscreen first, then exit playback |
| Enter / Space | Show player controls if hidden, or play and pause if visible |

App-wide: **Escape** goes back (or home when there's nothing to go back to), **Enter** activates the focused item, **F11** toggles fullscreen, **Ctrl+Q** quits.

### Changing the audio language or subtitles

- In the player, use the **Audio Track** and **Subtitle Track** buttons.
- Before pressing Play, the movie or episode page also lets you choose the tracks, handy on a TV.
- If audio or subtitles are slightly out of step, the player has delay controls for each.
- The default language and whether subtitles show at all are under Playback & SyncPlay > **Subtitle Preferences**. Size, font and colours are under **Subtitle Customization**, with a separate style for HDR films.

### Speed, skipping intros, and what plays next

- **Playback speed** has its own button in the player. On a keyboard use , and . and on a TV hold Pause for a quick 2x.
- **Skip Intro** and **Skip Credits** buttons appear when the server knows where those segments are. Under Playback & SyncPlay > **Automation & Queue** you can make each segment type skip on its own, and choose whether the buttons hide themselves.
- **Next Up** counts down at the end of an episode. The same Automation & Queue screen controls autoplay and the still-watching check.
- **Cinema Mode** plays trailers or pre-rolls before a film, when the server provides them.

### Rearranging the player

Playback & SyncPlay > Video Playback Preferences > **Player Buttons** lets you show, hide and reorder every button in the player, separately per device type. **Progress Bar Time** sets what the six time slots around the progress bar show: elapsed, remaining, the clock time the film ends at, or nothing.

## Casting and playing on another device

1. Open a movie or episode and tap the **Cast** button, or tap it inside the player.
2. Pick a device. Moonfin lists **Google Cast** devices (Android and desktop), **AirPlay** devices (iPhone, iPad, Mac), **DLNA** receivers, and under **Remote Playback** any other Jellyfin app signed in to your server.
3. A small player bar controls what's playing on the other screen: play, pause, seek, volume, and Stop.

### Remote Control

You can also steer another Jellyfin app on your network without playing anything from your device:

1. Tap your **avatar** in the top toolbar and choose **Remote Control**.
2. Pick a device. Each shows its name, what it's playing, and a device type icon.
3. Send it commands: play something on it, pause, stop, change volume, or seek.

<details>
<summary><b>Advanced:</b> what has to be true for this to work</summary>

- Works with desktop clients, mobile apps, web players, smart TV apps, and other Jellyfin-compatible players.
- The target device must be registered with your Jellyfin server, online, and connected to the same server instance.
- You must have playback permission for the content.

</details>

## Requesting movies and shows you don't have (Seerr)

This needs Seerr connected in the Moonbase server plugin by whoever runs your server. Then:

1. Go to Settings > Integrations > **Seerr** and sign in. **Jellyfin** as the account type uses your normal server login.
2. Search for something that isn't in your library. It opens the same page as anything you already have, with a **Request** button (and **Request 4K** if your server offers it).
3. Under **Requests** you can see the status of everything you asked for, with a progress bar while it downloads, and **Cancel Request** if you change your mind.

The same Seerr screen in Settings turns on discovery rows for the home screen (Trending, Popular, Upcoming, Recently Added) and notifications when a request is approved or arrives.

## Downloads for offline viewing

Open a movie, episode, album or book and tap **Download**. Seasons and albums have **Download All**. Everything you saved is under the **Downloads** entry in the navigation, and plays with the same controls as streaming. Full details, including quality presets and where the files go, are on the [Downloads](Downloads) page.

On Android TV the download buttons are off until you turn on Personalization > Navigation > **Show Downloads Button**.

## Downloading subtitles

1. Open any movie or episode page.
2. Find the **Subtitles** section.
3. Tap the **download icon** next to the track you want.

Downloaded subtitles are saved with your media and work offline. This needs the OpenSubtitles plugin on the server.

<details>
<summary><b>Advanced:</b> telling similar tracks apart</summary>

Each search result carries badges under its name saying what it actually is: **SDH**, **AI Translated**, **Machine Translated**, and the frame rate it was timed against. That lets you tell two similarly named tracks apart before downloading either. Synchronized timing is preserved during download, and you can pick your preferred format (SRT, ASS, VTT) from what your server offers.

</details>

## Making the app look the way you want

Everything below is under Settings > **Personalization**.

| You want to change | Go to |
|---|---|
| Colours and overall look | General Style > **App Theme**. The **Theme Store** has community themes, **Saved themes** keeps the ones you liked, and **OLED Mode** gives true blacks |
| Where the navigation bar sits and what's on it | **Navigation**: Left Sidebar, Top Bar or Bottom Bar, plus which buttons show, such as Downloads and admin messages |
| The big banner at the top of Home | **Media Bar**: six styles or off, trailer autoplay, trailer sound |
| Which rows are on Home and in what order | Home Screen > **Home Sections**. Per Row Image Type picks posters or thumbnails per row |
| How a movie or show page is laid out | **Details Screen**, and **Action Buttons** for which buttons appear there |
| Which libraries show up at all | Libraries > **Library Visibility** |
| A screensaver, seasonal effects, theme music, the loading animation | Their own entries under Personalization |

Moonbase users get most of these synced between their devices.

## Parental controls and a PIN

Under Settings > **Account & Security**:

- **PIN Code**: Enable PIN Code, then choose whether a PIN is needed to open your account at all. Change or remove it here too.
- **Blocked Ratings**: hide anything above a chosen age rating.

Combined with a separate server user for each child, this keeps grown-up libraries out of reach on a shared TV.

## More than one server

Tap your avatar > **Add Server**. Moonfin shows all libraries together, each labelled with its server, and Continue Watching and Next Up pull from every server. Server management, including removing one, is in the same avatar menu.

## Typing on a TV

The keyboard that opens for text fields on TV has a few tools beyond the letter grid:

- **Caret keys** (‹ and ›) move the cursor through the text, so you can fix a typo in place. Holding OK keeps the caret walking.
- **Backspace**: holding OK keeps deleting. On touch screens, a long press clears the whole field.
- **Paste key** (clipboard icon) inserts the clipboard at the cursor. Handy for server addresses or passwords copied from a password manager.
- **Accents and extra symbols**: keys marked with a small dot hold more characters. Hold OK on the key (or long press on touch), then pick with the direction keys.
- **Suggestion chips** above the keys offer recent searches, previously used usernames at sign-in, and known server addresses. Passwords never show suggestions.
- **Number pad**: numeric fields such as PINs and ports get a large phone-style pad.
- **Layouts** follow the app language, with AZERTY for French and QWERTZ for German, Czech, Slovak, Hungarian, Croatian, and Slovenian.
- **System keyboard key** hands the field to the platform keyboard, for voice input or other languages.

Or skip typing altogether: use **Quick Connect** to sign in (see [Getting Started](Getting-Started#step-2-sign-in)), and the Paste key for addresses.

## Power user corner

- **Custom mpv settings** for shaders and scaling on Windows, Linux and Android: [Custom mpv Configuration](Custom-mpv-Configuration).
- **SyncPlay**, watching in sync with friends on the same server, lives in the navigation and under Playback & SyncPlay > SyncPlay.
- **The admin panel** (Settings > Administration) manages users, libraries, devices and logs without leaving the app, if your account is a server admin.
