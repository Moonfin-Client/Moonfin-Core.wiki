# Playback and Codecs

Moonfin picks the best playback engine for each platform on its own, so most people never need to change anything here. This page explains which engine each platform uses and what plays without transcoding.

## In plain words

- **Direct play** means the file goes to your device exactly as it is. Best quality, no work for the server.
- **Transcoding** means the server converts the file on the fly because your device can't play some part of it. It needs a strong server, can look softer, and stutters when the server can't keep up.
- Moonfin direct plays whenever it can. It tells the server everything your device can decode, so a transcode only happens when something really can't be played as is.
- If playback looks worse than you expect, or the server gets loud when you press play, start with [Common Problems](Common-Problems#video-is-blurry-stutters-or-the-server-gets-loud). The rest of this page is the detail behind those fixes.

## Backend by platform

| Platform | Backend | Notes |
|---|---|---|
| Android phones and tablets | Native Media3 / ExoPlayer (default), media_kit (libmpv) available | Change it under Settings > Playback > Video |
| Android TV / Google TV / Fire TV | Native Media3 / ExoPlayer | Dolby Vision Profile 7 direct play, audio passthrough |
| Windows, Linux, Web | media_kit (libmpv) | Broad codec coverage without platform-specific frameworks |
| iOS, Apple TV (tvOS), macOS | AetherEngine (native Apple engine) | Dolby Vision Profile 7 conversion, TrueHD direct play on iOS |

<details>
<summary><b>Advanced:</b> backend details</summary>

- The Android backend does hardware codec probing and HDR detection, so what direct plays follows what your device can actually decode. media_kit (libmpv) stays selectable there as the legacy option.
- On macOS, media_kit remains only for trailers and theme music. Main playback is AetherEngine.
- AetherEngine converts Dolby Vision Profile 7 dual layer to Profile 8.1 in real time via libdovi, so dual layer content keeps Dolby Vision. TrueHD direct plays on iOS, and HEVC transcodes work on Apple platforms.

</details>

## Dolby Vision Profile 7 on Android TV

Profile 7 is the Dolby Vision flavor found in UHD Blu-ray remuxes. No other Android client can direct play it, because ExoPlayer refuses the profile outright. Moonfin rewrites the Dolby Vision metadata as the stream arrives, so those files direct play and the server does no work. The video is never re-encoded.

What happens depends on your device:

| Device | Result |
|---|---|
| Profile 7 decoder, such as an Nvidia Shield | Played untouched |
| Profile 8 decoder and a Dolby Vision display | Metadata converted to Profile 8.1, real Dolby Vision |
| Anything else | Metadata stripped, the HDR10 picture underneath plays as plain HEVC |

The **Dolby Vision Profile 7 direct play** setting controls this. Auto picks the route for your device. Enabled forces direct play. Disabled restores the old transcode.

<details>
<summary><b>Advanced:</b> dual layer MKVs and diagnostics</summary>

- Dual layer MKV remuxes keep their Dolby Vision data in block additions, which the stock reader discards. Moonfin reads it back out and converts it the same way.
- An advanced switch always takes the HDR10 path, for setups where a converted stream looks wrong.
- Playback reports record which route was taken, where the metadata came from, and what the converter produced, so a problem file can be diagnosed from a log alone.

</details>

## Codec support

The libmpv path gives broad codec coverage without relying on platform-specific frameworks:

| Category | Supported Formats |
|----------|-------------------|
| **Video** | H.264, HEVC (H.265), VP8, VP9, AV1, MPEG-2, MPEG-4, VC-1 |
| **Audio** | AAC, MP3, FLAC, Opus, Vorbis, AC3 (Dolby Digital), EAC3 (Dolby Digital Plus), DTS, TrueHD, PCM (16-/24-bit), ALAC |
| **Containers** | MP4, MKV, WebM, AVI, MOV, TS / M2TS, WMV / ASF |
| **Subtitles** | SRT, ASS / SSA, VTT / WebVTT, TTML, SUB, plus bitmap (PGS, DVB, VobSub) on desktop |
| **HDR** | Dolby Vision, HDR10+, HDR10, HLG, with automatic detection and signaling |
| **HW Accel** | VA-API, QSV, NVENC, VideoToolbox, V4L2, RKMPP |

The Android TV backend probes the device's own decoders rather than assuming a fixed list. Formats it can't demux, such as ASF and WMV, are handed back to the server for a remux instead of failing on the device.

<details>
<summary><b>Advanced:</b> hardware capability probes</summary>

Moonfin asks the device what its display and audio chain actually support rather than assuming a fixed list. On a cold boot those probes can race the HDMI handshake and come back saying the device supports nothing, which forces the server to transcode everything until the app is restarted.

To prevent that, the last known good answer is saved and reused on the next launch, and a fresh probe runs when the app resumes. A probe result is only written when it's sound, so the cache can never hold the empty state, and a genuine change like a soundbar being unplugged still lands. Results are keyed to the device build, so a firmware update discards them.

</details>

## Audio passthrough

On the TV backends (Android TV via Media3, Apple TV via AetherEngine), Moonfin can send AC3, EAC3, DTS, DTS-HD, TrueHD, and Atmos untouched to your AV receiver. Anything the receiver can't take is decoded in software and sent as PCM, so a track always plays.

<details>
<summary><b>Advanced:</b> passthrough modes and transcoding behavior</summary>

- Android TV has two modes. **Auto** follows what the hardware probe reports, which suits most setups. **Manual** exposes a toggle per codec, for devices that misreport what their receiver accepts.
- Every audio codec Moonfin can decode is advertised to the server, so an audio track alone no longer forces a video transcode. When audio does need converting, the video stream is copied rather than re-encoded.

</details>

## Subtitles

- Embedded ASS fonts reach the libass renderer on Apple platforms, so styled subtitles render with their intended fonts.
- Bitmap subtitles like PGS are positioned on the video itself rather than the whole player view.
- During Live TV, embedded CEA-608/708 closed captions display on all platforms.

<details>
<summary><b>Advanced:</b> a separate subtitle style for HDR</summary>

What reads well on an SDR picture often blows out on HDR. The text color, stroke color, background color, size, offset, and weight can all be set separately for HDR playback, and they sync through the Moonbase plugin like the SDR ones.

</details>

## Tuning playback

On Windows, Linux, and Android with the mpv engine selected, you can supply your own `mpv.conf` for custom shaders, scaling algorithms, and tone mapping. This doesn't apply to iOS, Apple TV, or macOS, which play through AetherEngine. See [Custom mpv Configuration](Custom-mpv-Configuration).
