# Common Problems

Plain fixes for the things people ask about most. Try the steps in order. If none of them help, the last section tells you what to send so someone can look into it.

## Can't connect to the server

1. **Open the address in a web browser on the same device.** If the browser can't reach it either, the address or the network is the problem, not Moonfin.
2. **Are you on the same Wi-Fi as the server?** Addresses like `192.168.x.x`, `10.x.x.x` or a plain name like `mynas` only work at home. Away from home you need an address the server owner set up for outside access, or a VPN into your home.
3. **Check the port.** Moonfin tries 8096 and 8920 by itself. If the server uses another port, type it after the address, like `mynas:8000`. Silo is on 8090 with its Docker Compose setup, or 8080 without Docker, so type that port for a Silo server.
4. **Turn off VPN apps and private DNS on the phone** for a moment. They often block home network addresses.
5. **"This server's certificate isn't trusted"** means the server uses a self-signed or home-made certificate. If it's a server you or someone you trust runs, press the button under the message to allow it and retry, or turn on Settings > Account > **Allow Self-Signed Certificates** beforehand. Otherwise use the plain `http://` address on your home network, or ask the server owner for a proper certificate.
6. **"This server needs a client certificate"** means the server, or a proxy in front of it, only lets in devices that present a certificate (mTLS). Press **Add client certificate** and pick the `.p12` or `.pfx` file the server owner gave you, or add it ahead of time under Settings > Account > **Client certificates**. On Android TV, Fire TV and Apple TV, **Send from phone** shows a QR code that opens a one time page on your local network where you pick the file. In the web app the browser handles certificates itself.
7. **Is the server actually running?** Restart it, and check its firewall allows the port.

## Login failed

- Usernames and passwords are case sensitive. Try signing in on the server's web page with the same details.
- After several wrong attempts the server locks the account for a while. An admin can unlock it under the server's user settings.
- **Quick Connect** codes expire after a few minutes. Ask for a new one, and enter it on a device that is already signed in to the same server. If it says Quick Connect is disabled, an admin turns it on in the Jellyfin Dashboard > General.

## Video is blurry, stutters, or the server gets loud

When your device can't play a file as it is, the server converts it on the fly. That is called **transcoding**. It makes the server work hard, can look softer, and stutters if the server can't keep up. Moonfin plays files untouched whenever it can, so transcoding means something in the chain said no.

Usual reasons and what to do:

| Reason | Fix |
|---|---|
| Slow Wi-Fi to the TV or phone | Use a network cable on the TV, or move the router. A 4K file needs a steady, fast connection. **Buffer Ahead** under Playback > Quality & Decoding loads more of the video in advance |
| A quality limit is set | Check **Max Streaming Bitrate** and **Max Resolution** under Playback > Quality & Decoding and raise them |
| The audio track is something the device can't play | Pick another audio track in the player, or set up passthrough if you have a receiver (next section) |
| Image-based subtitles (PGS, VobSub) on some platforms | Choose a text subtitle track (SRT) instead, or download one from the item's page. On Android, a PGS subtitle in a separate `.sup` file plays without a transcode, only PGS inside the video file still needs one |
| Dolby Vision Profile 7 files on Android TV | Playback > Quality & Decoding > **Dolby Vision Profile 7 Direct Play**. Auto is the right choice for most devices |
| The file format is unusual (WMV, AVI) | The server remuxes these. Nothing to do on the client. Apple devices play AVI files as they are |

To see what actually happened: on desktop press **I** during playback for the stream information. On any platform, turn on logging (Settings > About > Diagnostics & Logging), play the item again, and the report names who declined direct play and why.

## No sound, or no sound on some movies

- **Playing through the TV's own speakers:** TVs can't play DTS or TrueHD. Moonfin normally converts those to something the TV understands. If a film is silent, go to Playback > Audio and set **Passthrough** to **Auto** or **Disabled**.
- **A soundbar or AV receiver over HDMI (Android TV, Windows, Linux):** set Passthrough to **Auto**. If Auto guesses wrong for your receiver, choose **Manual** and tick only the formats the receiver supports.
- **Passthrough is silent, crackles or drops out on Android TV:** in the same Audio settings, set **Passthrough Output** to **App packer (AudioTrack IEC)**. Some devices pack the bitstream badly, and this has Moonfin do it instead. It shows when the Media3 engine is in use.
- **TrueHD plays without Atmos on Android TV:** set **Passthrough Output** to **App packer for TrueHD only**. It helps when the full app packer stops other formats from playing.
- **One codec gives the TV or receiver trouble**, such as DTS: tick it under Playback > Audio > **Transcode Audio Codecs**, and the server converts just that audio while the video plays untouched.
- **Apple TV:** there are no passthrough settings, since the Apple TV decides what reaches your receiver. Check its own Settings > Video and Audio > Audio Format.
- **Sound out of sync:** the audio track menu in the player has an **Audio Delay**. If every video is off by the same amount, set it once under Playback > Audio on Android, Windows and Linux. Small offsets are normally the TV's processing, try the TV's game or PC picture mode.

## Subtitles missing, wrong, or ugly

- Pick the track in the player: the subtitles button, or **C** on a keyboard. Off means none is selected.
- Language and when subtitles show by default live under Playback > **Subtitles**.
- Size, color and background are under Subtitles > **Subtitle Customization**. HDR films can have their own style there. While a text subtitle plays, the player's subtitle menu also has **Subtitle Size** and **Vertical Offset** under the track list.
- Subtitles early or late? The subtitle track picker in the player ends with a **Subtitle Delay** row that opens at the top of the player, with minus, Reset and plus in 100 ms steps and a timeline of the subtitle lines. On Android it shifts them by up to 5 seconds either way, and it goes back to zero when you start something new.
- The menu asks for a primary or secondary track? **Secondary Subtitles** is on under Playback > Subtitles. Turn it off for a single list again.
- No suitable track? Open the movie or episode page, find the **Subtitles** section, and tap the download icon. This needs the OpenSubtitles plugin on the server.
- Subtitles from a file with the same name as the video appear only if the server picked them up. Rescan the library on the server.

## Dolby Vision or HDR looks green, purple, washed out or too dark

- **Android TV:** set Playback > Quality & Decoding > **Dolby Vision Profile 7 Direct Play** to Auto. If the colors are still wrong on that one file, set it to Disabled and let the server handle it.
- **Fire TV 4K or 4K Max, sound but a black screen** on Dolby Vision files that also carry HDR10+: turn on Playback > Quality & Decoding > **Play Dolby Vision with HDR10+ as HDR10+**. It only shows on the devices that need it.
- **Windows:** HDR reaches the display untouched only when Windows has the display in HDR mode and **Video Renderer**, under Playback > Quality & Decoding, is on one of the Native window options. **In-app** converts HDR to SDR. The **HDR** line in the playback information (**I**) says *converted from* when HDR went out as SDR. See [Playback and Codecs](Playback-and-Codecs#hdr-on-windows).
- **Linux:** HDR needs a Wayland desktop with HDR turned on. On X11, or when the desktop can't take HDR, it's converted to SDR. See [Playback and Codecs](Playback-and-Codecs#hdr-on-linux).
- Check the TV's HDMI input is set to its enhanced or deep color mode, and the HDMI cable is rated for 4K HDR.
- Some boxes only output HDR when the TV's picture mode allows it. Try another picture mode.

## Black screen or crash when the app starts

- **Android and Android TV:** clear the app's storage (Settings > Apps > Moonfin > Storage > Clear storage), open it, and sign in again.
- **Linux:** with the AppImage or the tar.gz, install the `xdg-user-dirs` package, and for the tar.gz install mpv (`libmpv`) too. The deb, rpm and AUR packages pull in `xdg-user-dirs` for you.
- **Windows:** update the graphics driver from the GPU maker's website.
- If it keeps happening, collect a log (see the end of this page) right after it fails.

## Home screen is empty or rows are missing

- Rows can be switched off. Check Appearance > Home Screen > **Rows** and **Row Options**. The Rows editor lists disabled rows separately, grouped by kind, and hides rows that can't show, such as Live TV on a server without channels.
- A library can be hidden under Appearance > Libraries > **Library Visibility**.
- Pull down to refresh, or use **Retry Home Rows** when it appears.
- If a whole server's rows are gone, tap your avatar and check the server is still connected.
- The JustWatch and TMDB rows and game rows on Home need Moonbase 3.1.1 on the server.
- Upcoming Movies or Upcoming Series gone since updating? See [Upcoming rows or the Calendar are missing](#upcoming-rows-or-the-calendar-are-missing).

## Upcoming rows or the Calendar are missing

- The Upcoming Movies and Upcoming Series rows, and the Calendar, need Moonbase 3.1.0 on Jellyfin and Emby, or Moonbase for Plex. On an older Moonbase, the Upcoming rows you had in 3.0.0 won't show until the server plugin is updated.
- On Jellyfin and Emby, Moonbase reads the calendar through Seerr, so Seerr has to be linked to Sonarr or Radarr. On Plex, Sonarr or Radarr are set in Moonbase for Plex's own admin page. See [Calendar](https://github.com/Moonfin-Client/Plugin/wiki/Calendar) on the Moonbase wiki.
- These rows no longer have their own switches. They're listed under Appearance > Home Screen > **Rows** once the server can fill them.
- No Calendar button? Check **Show Calendar Button** under Appearance > Navigation Bar. On a phone the Calendar is in the **You** menu.

## Smart Search shows no extra row

- A server admin has to turn Smart Search on in the Smart Search tab of the Moonbase plugin first. It's off by default.
- It only runs on searches of two or more words. A single word uses the normal search.
- The second row, with titles you don't have yet, also needs a TMDB key and Seerr on the server.

## Watch Parties are missing or say they need Moonbase

- On Jellyfin and Emby, Watch Parties need Moonbase 3.1.0. On Plex they need Moonbase for Plex. Without it Jellyfin falls back to SyncPlay, and Emby and Plex show **Watch Parties need Moonbase on this server**.
- Check that the **Watch Parties** switch is on under Settings > Playback > Watch Parties. For a button in the navigation, turn on **Watch Parties button** under Appearance > Navigation Bar.
- **On Silo**, parties use Silo's own rooms and need no Moonbase. **This server doesn't offer Watch Party** means Silo has rooms turned off, or your account isn't allowed to use them, so ask whoever runs the server.
- Silo parties have no chat, reactions, room list or Home row. Subtitles the host picks for everyone and members' avatars need Moonbase for Silo.

## Downloads won't start, or disappeared

- On Android TV and Fire TV the download buttons are off until you turn on Settings > Storage > **Enable Offline Downloads**.
- No **Downloads** entry in the navigation? It only appears once something is saved. If it still doesn't show, check Appearance > Navigation Bar > **Show Downloads Button**.
- **Not enough storage** means the file won't fit in the device's free space, and **Storage limit reached** means it won't fit under your **Storage Limit**. Free up space or raise the limit, and check the folder under Settings > Storage > **Download Location**.
- Downloads vanishing after you watch them? **Remove Watched Downloads** under Settings > Storage, or **Download Next Episodes** under Smart downloads, deletes watched ones. Set the first to Never or **Ask me**, or turn on **Keep Downloaded** on the download sheet for that title.
- A download in a smaller quality waits for the server to convert the file first. The **Active Downloads** tab shows the server's progress before the first byte arrives.
- On iPhone, downloads live inside the app. Deleting the app removes them.
- Auto-downloads of a smaller quality only run while Moonfin is open. See [Downloads](Downloads#auto-downloading-new-episodes).
- Apple TV can't download at all. In the web app, a download goes to your browser's own downloads instead. See [Downloads](Downloads).
- On a Silo server, the download buttons only show when Silo has downloads turned on and your account is allowed to download.

## My TV or speaker doesn't show up when casting

- The phone and the TV must be on the same network. Guest Wi-Fi and some mesh systems keep devices apart.
- **Google Cast** devices show on Android and desktop. **AirPlay** only works from an iPhone, iPad or Mac. **DLNA** needs the receiver's DLNA or media renderer function switched on.
- **Remote Playback** (playing on another Jellyfin app) only lists devices that are signed in to the same server and currently open.

## A controller or remote does nothing in the menus

- Turn on Appearance > **Gamepad Navigation** to move around the app with a controller, on Android TV too. It's off by default everywhere but Apple TV.
- For controllers inside games, see [Retro Games](Retro-Games#controls). The mapping screen has a test panel that shows what the app receives.

## A retro game won't start

- If the error screen offers **Emulator settings**, open it and reset or change the setting you changed last, then press **Try again**. The same settings are under Playback > **Emulator Cores**, next to each core.
- **Android:** the game's detail screen has an experimental **Hardware rendering** switch. If games stopped starting after it was turned off, turn it back on, because some cores, Nintendo 64 among them, can only render in hardware.
- Where the detail screen has a core button, switching the game to **EmulatorJS (WebView)** often gets it running.
- **PSP in the web app** on Jellyfin needs **Isolate the web app for PSP games** turned on in the Moonbase plugin. See [Retro Games](Retro-Games#platform-support).
- **PlayStation games** in cue/bin, a big `.zip` or a `.7z` need plugin 2.5.0 on the server. `.7z` works on Emby from Moonbase 3.1.0, so with an older plugin on Emby use a `.zip` or the loose cue/bin. If the player says **This archive doesn't hold a PlayStation disc image**, the zip holds something no core reads, such as PSN `.pkg` files. Use a `.chd`, a `.pbp`, or a `.cue` with its `.bin` files instead.

## A title shows "4K - Deleted" but the 4K file plays fine

Moonfin shows what Seerr reports, and Seerr tracks HD and 4K as two separate states. A title marked available in HD and deleted in 4K renders exactly as that badge. The usual cause is one Radarr added to Seerr twice, once as the normal server and once as the 4K server, where the 4K entry lost its 4K flag.

To fix it, open Seerr's Radarr settings and confirm the entry you use for 4K is still marked as a 4K server, set it back if not, and rescan. Seerr advises against adding the same Radarr twice. Tracked upstream as [seerr#2953](https://github.com/seerr-team/seerr/issues/2953).

## The app says an update is available but nothing happens

- Store installs update through their store. Open Google Play, the Amazon Appstore or the App Store and check for updates there.
- Installs from the Releases page tell you a new version is out. Download the new file and install it over the old one, exactly as the first time. See [Installation](Installation#updating).
- Sideloaded iPhone and Apple TV copies have to be signed again with the new file.
- Your current version is shown under Settings > About.

## Reinstalling still shows my old server and profiles

That data wasn't left behind by accident, and on most platforms an uninstall does remove it. The usual culprits are a desktop uninstaller leaving your configuration folder in place, on macOS the container under `~/Library/Containers` surviving a drag to the Trash, or on Android a backup made by a version before 3.1.1.

[Where Your Data Is Stored](Where-Your-Data-Is-Stored) lists the exact path for every platform and how to clear it properly.

## Hardware decoding doesn't work on Linux

**Hardware Decoding** (Settings > Playback > Quality & Decoding) is off by default on Linux. With it on, Moonfin uses your system's libva and the VA driver your distro installed. If playback still uses a lot of CPU:

- **Check libva and the driver.** `vainfo`, from your distro's `libva-utils` package, should name your GPU's driver and list the codecs it decodes. AMD GPUs use Mesa's driver, Intel GPUs use Intel's media driver, and NVIDIA needs `nvidia-vaapi-driver`.
- **Check the codec.** A codec missing from that list plays in software. Some GPUs and drivers only decode a few, like AV1 and VP9.
- **Update Moonfin.** Older AppImage, tarball, deb and rpm releases carried their own libva, which couldn't find or load the drivers on Fedora, Arch, openSUSE and other newer distros.

To see what mpv picked, use the check under [Checking that your settings took effect](Custom-mpv-Configuration#checking-that-your-settings-took-effect) and ask for `hwdec-current`. It says `vaapi` when hardware decoding works and `no` when it doesn't.

## The clock is hours off in the Linux Flatpak

The clock and "Ends at" use your system's local time. On some distros, mostly NixOS, Flatpak can't pass the host timezone into the sandbox, so every Flatpak app falls back to UTC. The AppImage, .deb and other non-Flatpak installs aren't affected.

The commands below use the Flathub app ID. If you installed the Flatpak from the Releases page, use `org.moonfin.linux` instead.

To check, run `flatpak run --command=date io.moonfin.moonfin`. If it prints UTC, the sandbox is the cause. Then either:

- **Fix only Moonfin:** `flatpak override --user --env=TZ=Europe/Berlin io.moonfin.moonfin`, using your own zone.
- **Fix every Flatpak app on NixOS:** add `environment.etc."timezone".text = config.time.timeZone;` to `configuration.nix`, rebuild, then restart the apps.

Tracked upstream in [nixpkgs#238386](https://github.com/NixOS/nixpkgs/issues/238386) and [flatpak#3338](https://github.com/flatpak/flatpak/issues/3338).

## No notifications, or too many

- Choose what you hear about under Settings > Integrations > **Notifications**. It needs Moonbase on your server, and the page isn't there on Silo. **New Episodes**, **Recordings**, **Quiet Hours** and **Notification History** need Moonbase 3.2, and so does the whole page on Plex.
- **Send Test Notification** on that page checks that your server can reach your phone.
- During **Quiet Hours** phone alerts are held, and you get one summary when they end.
- TVs only show a banner while Moonfin is open.

## Still stuck

1. Follow [Collecting Logs](Collecting-Logs). It takes two minutes and is usually the difference between a fix and a shrug.
2. Open a [GitHub issue](https://github.com/Moonfin-Client/Moonfin-Core/issues/new/choose) with the log, your device, the app version from Settings > About, and what you expected to happen.
3. For quick questions, the [Discord](https://discord.gg/moonfin) is friendly.
