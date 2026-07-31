# Playback and Codecs

Moonfin selects the best playback backend for each platform. Android, Windows, Linux, and web use [media_kit](https://github.com/media-kit/media-kit) (libmpv), Android TV uses a native Media3 and ExoPlayer backend with hardware codec probing and audio passthrough, iOS, Apple TV, and macOS use AetherEngine, a native Apple playback engine, and Samsung TV (Tizen) uses the native AVPlay player. On macOS, media_kit remains only for trailers and theme music.

## Backend by platform

| Platform | Backend | Notes |
|---|---|---|
| Android, Windows, Linux, Web | media_kit (libmpv) | Broad codec coverage without relying on platform-specific frameworks |
| Android TV / Google TV | Native Media3 and ExoPlayer | Hardware codec probing, audio passthrough, HDR detection |
| iOS, Apple TV (tvOS), macOS | AetherEngine (native Apple engine) | Dolby Vision Profile 7 conversion, TrueHD direct play on iOS, HEVC transcodes |
| Tizen (Samsung TV) | Native AVPlay (`video_player_tizen`) | See the limitations in [Installation](Installation) |

## AetherEngine on Apple platforms

AetherEngine converts Dolby Vision Profile 7 dual layer to Profile 8.1 in real time via libdovi, so dual layer content keeps Dolby Vision. TrueHD direct plays on iOS, and HEVC transcodes work on Apple platforms.

## Codec support

The libmpv path gives broad codec coverage without relying on platform-specific frameworks:

| Category | Supported Formats |
|----------|-------------------|
| **Video** | H.264, HEVC (H.265), VP8, VP9, AV1, MPEG-2, MPEG-4, VC-1 |
| **Audio** | AAC, MP3, FLAC, Opus, Vorbis, AC3 (Dolby Digital), EAC3 (Dolby Digital Plus), DTS, TrueHD, PCM (16-/24-bit), ALAC |
| **Containers** | MP4, MKV, WebM, AVI, MOV, TS / M2TS, WMV / ASF |
| **Subtitles** | SRT, ASS / SSA, VTT / WebVTT, TTML, SUB, plus bitmap (PGS, DVB, VobSub) on desktop |
| **HDR** | Dolby Vision, HDR10+, HDR10, HLG - automatic detection and signaling |
| **HW Accel** | VA-API, QSV, NVENC, VideoToolbox, V4L2, RKMPP |

## Audio passthrough

On the TV backends (Android TV via Media3 and Apple TV via AetherEngine), Moonfin also supports bitstream audio passthrough for AC3, EAC3, DTS, DTS-HD, TrueHD, and Atmos to AV receivers, with per-format toggles, alongside Dolby Vision Profile 7 direct play on Android TV.

## Subtitles

Embedded ASS fonts reach the libass renderer on Apple platforms, so styled subtitles render with their intended fonts. Bitmap subtitles like PGS are positioned on the video itself rather than the whole player view. During Live TV, embedded CEA-608/708 closed captions display on all platforms.

## Tuning playback

On Windows, Linux, and Android when the mpv playback engine is selected, you can supply your own `mpv.conf` for custom shaders, scaling algorithms, and tone mapping. This doesn't apply to iOS, Apple TV, or macOS, which use AetherEngine. See [Custom mpv Configuration](Custom-mpv-Configuration).
