# Collecting Logs

A log is usually the difference between a bug being fixed and being closed unsolved. This page shows how to capture one and attach it to a bug report.

## The short version

1. Go to **Settings > About > Diagnostics & Logging** (or type `logs` into the settings search).
2. Turn on **Diagnostic Logging**.
3. Make the problem happen again.
4. **Don't restart the app.** Go straight back to **Settings > About > Diagnostics & Logging**.
5. Press **Copy all logs** and paste the report into your GitHub issue, inside a code block:

````
```
paste the report here
```
````

That's the whole procedure. The rest of this page explains why it works this way and what else the screen can do.

## Why you have to reproduce the problem

Two things about Moonfin's logging decide the whole procedure:

- **It's off by default.** Nothing is being recorded right now.
- **It's kept in memory only.** There's no log file on disk, and closing or restarting the app throws the buffer away.

So you can't collect a log for something that already happened. Turn logging on first, then make the problem happen again.

The buffer holds the most recent 2000 entries. If you keep using the app after reproducing the problem, the interesting part can get pushed out, so send the report soon after. The **Reports** heading shows how many entries were captured. If it says zero, logging was not on while you reproduced the problem, so start again.

## Sending the report

The report has to end up on the GitHub issue itself. Nothing in the app sends it to the developers.

**Copy all logs** is the route to use. It works on every platform and every server type, and it works even when you aren't signed in to a server, which makes it the only option for login and connection problems. To send a single line rather than everything, tap any entry under **Recent logs** to copy just that one.

<details>
<summary><b>Advanced:</b> the "Send report to server" button</summary>

This button uploads the report to Moonbase on **your own server**, the one you're signed in to. That's the same on every server type: Jellyfin, Emby, Plex and Silo. It sends nothing to the Moonfin developers. The filename it shows afterwards, something like `upload_Moonfin_1.0.0_20260802.log`, is meaningless to anyone who can't read that server, so posting the filename on an issue achieves nothing.

It's worth using in one situation: you administer that server, and you'd rather attach a file than paste a wall of text. Send the report, then fetch the file Moonbase wrote. On Jellyfin and Emby it lands in the server's log folder: open **Administration > Logs**, find the file, and use **Save log file** to write it to disk so you can drag it onto the issue. On Plex and Silo it's in Moonbase's own log.

The button is disabled when logging is off, when no entries have been captured yet, or when the server won't take a report. Whatever the server type, it needs Moonbase installed with **Enable client log upload** left on in its settings, which is the default. On Plex that means Moonbase for Plex running next to the server, and on Silo the Moonbase plugin. The button's subtitle tells you what's missing.

</details>

<details>
<summary><b>Advanced:</b> crash reports</summary>

When the app hits an error it can't recover from, it saves a short report even with diagnostic logging off: the error itself, plus the last few hundred entries before it if logging was on. **Send Crash Reports to Server**, on the same screen and on by default, sends it to Moonbase on **your own server** the next time the app connects, the same way as Send report to server, so it needs Moonbase with client log upload turned on, on any server type. Nothing goes anywhere else. At most three reports wait at a time and they're dropped after 14 days. Turning the switch off discards any that haven't been sent.

On Android 11 and later, Moonfin also looks at how the previous run ended when it starts. A crash, a native crash, an ANR (the app frozen long enough for Android to step in), a failed start, or the system killing it for memory while it was on screen is written into the log and queued as a crash report in the same way. On Android 12 and later a native crash includes the crashing thread, its top frames and its last error logs.

</details>

<details>
<summary><b>Advanced:</b> filtering and clearing</summary>

- Under **Recent logs**, the **Filter** control limits the list to one category: General, Media, Seerr login, Network, Authentication, Playback, Sync, or Artwork. The filter only changes what you see on screen. **Copy all logs** and **Send report to server** always send the complete report, which is what we want, so please don't trim it by hand.
- **Clear captured logs** discards everything currently held. Useful for a clean report containing only one reproduction: clear, reproduce, send.
- It's fine to leave logging on while chasing an intermittent problem, though the buffer still doesn't survive a restart.

</details>

## What a report contains

Every report starts with a short header (app version, device, platform, entry count, on Android how long the device has been up, and on Windows and Linux the CPU architecture, including the PC's own when an x64 build runs on ARM), then one line per entry in the form `<timestamp> <level> [<category>] <message>`.

Reports are written for humans, so have a look before you post one publicly. Moonfin blanks out what it recognizes as private before an entry is stored: server addresses in URLs and error messages, IP addresses, and access tokens, API keys and authorization values in logged URLs all come out as `[REDACTED]`. The name of a credential stays, so the report still shows that one was sent. What's left can include your device name, library and media titles, and request paths. Reports never include your password. If you spot something sensitive that slipped through, replace it with `REDACTED` rather than deleting the line, so the surrounding timing still makes sense.

<details>
<summary><b>Advanced:</b> what the playback entries record</summary>

Playback entries carry a lot on their own, which is why a report is worth attaching even when the failure looks obvious:

- The **playback decision** for each item: whether it direct played, direct streamed, or transcoded, and the server's reasons
- The **audio path**: the decoder in use, and whether the track was bitstreamed to a receiver or decoded and sent as PCM
- On Android TV, what the **Dolby Vision** chain did with a Profile 7 file: which route it settled on, where the metadata came from, and what the converter produced
- **Playback errors** with the underlying cause rather than a bare message
- The **network calls** to the server, on Jellyfin and Emby alike, and on Android the Media3 player's own HLS streaming requests

</details>

<details>
<summary><b>Advanced:</b> server logs are a different thing</summary>

**Administration > Logs** shows your *server's* logs, not the app's. Those are Jellyfin's or Emby's own, they need admin rights, and they are useful for a different class of problem, transcoding decisions in particular. On Jellyfin and Emby, a client report Moonbase took from *Send report to server* also lands there.

</details>

## Before you capture a log

Some things that look like Moonfin bugs are the server, the network, or another service reporting something odd. [Common Problems](Common-Problems) lists the usual ones with their fixes, including the Seerr "4K - Deleted" badge. Worth a two minute look before you go further.

## Filing the issue

Attach the report to a [new issue](https://github.com/Moonfin-Client/Moonfin-Core/issues/new/choose) using the **Bug: Playback** template, and fill in the media details it asks for. The log tells us what the app did, and the media details tell us what it was trying to play. Both together are what makes a playback bug actionable.
