# Collecting Logs

A log is usually the difference between a bug being fixed and being closed unsolved. This page shows how to capture one and attach it to a bug report.

## The short version

1. Go to **Settings > About > Diagnostics & Logging** (or type `logs` into the settings search).
2. Turn on **Enable diagnostic logging**.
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

This button uploads the report to **your own server**, the one you're signed in to. It sends nothing to the Moonfin developers. The filename it shows afterwards, something like `upload_Moonfin_1.0.0_20260802.log`, is meaningless to anyone who can't read that server, so posting the filename on an issue achieves nothing.

It's worth using in one situation: you administer that server, and you'd rather attach a file than paste a wall of text. Send the report, then open **Administration > Logs**, find the file, and use **Save log file** to write it to disk so you can drag it onto the issue.

The button is disabled when logging is off, when no entries have been captured yet, or when the server won't take a report. Jellyfin servers accept one out of the box. Emby has no endpoint for this of its own, so an Emby server needs the Moonfin plugin installed, with **Enable client log upload** left on in its settings. The button's subtitle tells you which of these applies.

</details>

<details>
<summary><b>Advanced:</b> filtering and clearing</summary>

- Under **Recent logs**, the **Filter** control limits the list to one category: General, Media, Seerr login, Network, Authentication, Playback, or Sync. The filter only changes what you see on screen. **Copy all logs** and **Send report to server** always send the complete report, which is what we want, so please don't trim it by hand.
- **Clear captured logs** discards everything currently held. Useful for a clean report containing only one reproduction: clear, reproduce, send.
- It's fine to leave logging on while chasing an intermittent problem, though the buffer still doesn't survive a restart.

</details>

## What a report contains

Every report starts with a short header (app version, device, platform, entry count), then one line per entry in the form `<timestamp> <level> [<category>] <message>`.

Reports are written for humans, so have a look before you post one publicly. They can include **your server's address**, device name, library and media titles, and request URLs. They don't include your password. If something is sensitive, replace it with `REDACTED` rather than deleting the line, so the surrounding timing still makes sense.

<details>
<summary><b>Advanced:</b> what the playback entries record</summary>

Playback entries carry a lot on their own, which is why a report is worth attaching even when the failure looks obvious:

- The **playback decision** for each item: whether it direct played, direct streamed, or transcoded, and the server's reasons
- The **audio path**: the decoder in use, and whether the track was bitstreamed to a receiver or decoded and sent as PCM
- On Android TV, what the **Dolby Vision** chain did with a Profile 7 file: which route it settled on, where the metadata came from, and what the converter produced
- **Playback errors** with the underlying cause rather than a bare message

</details>

<details>
<summary><b>Advanced:</b> server logs are a different thing</summary>

**Administration > Logs** shows your *server's* logs, not the app's. Those are Jellyfin's or Emby's own, they need admin rights, and they are useful for a different class of problem, transcoding decisions in particular. A client report you uploaded with *Send report to server* also lands there.

</details>

## Before you capture a log

Some things that look like Moonfin bugs are the server, the network, or another service reporting something odd. [Common Problems](Common-Problems) lists the usual ones with their fixes, including the Seerr "4K - Deleted" badge. Worth a two minute look before you go further.

## Filing the issue

Attach the report to a [new issue](https://github.com/Moonfin-Client/Moonfin-Core/issues/new/choose) using the **Bug: Playback** template, and fill in the media details it asks for. The log tells us what the app did, and the media details tell us what it was trying to play. Both together are what makes a playback bug actionable.
