# Custom mpv Configuration (Windows, Linux, and Android)

This is a power user feature, and playback works fine without it. If you want custom shaders, video scaling algorithms, or tone mapping, Moonfin can load your own `mpv.conf` file.

It applies only to the platforms that run libmpv: Windows, Linux, and Android when the mpv playback engine is selected. It doesn't apply to iOS, Apple TV, or macOS, which play through AetherEngine. See [Playback and Codecs](Playback-and-Codecs) for which backend each platform uses.

## Setup

1. Go to **Settings > Playback > Advanced mpv** and turn on **Enable Custom mpv.conf**.
2. Click **Custom mpv.conf Path** and point it at your `mpv.conf` file.
   - On **Android**, the easiest flow is to keep `mpv.conf` in a normal user folder (for example `Downloads`) and select it with the picker.
   - If no path is set, Moonfin checks the application support directory and the current working directory automatically.

Typical file locations:

- **Linux**: `~/.local/share/org.moonfin.linux/mpv.conf`
- **Windows**: `C:\Users\YourName\AppData\Roaming\org.moonfin\Moonfin\mpv.conf`
- **Android**: a normal user folder, selected via **Custom mpv.conf Path**

Those first two are Moonfin's application support folder, which is the directory it checks when no path is set. [Where Your Data Is Stored](Where-Your-Data-Is-Stored) lists it for every platform.

Files over **256 KB** are rejected.

## Example configuration

```ini
# Scaling and rendering
scale=lanczos
deband=yes
tone-mapping=hdr

# Video sync and interpolation
video-sync=display-resample
interpolation=yes

# Shaders (if using unsafe advanced)
# glsl-shader=/path/to/shader.glsl

# Color adjustments
gamma=1.1
saturation=1.05
```

## Allowed and blocked options

**Allowed options** (basic and advanced scaling, rendering):

- Scaling: `scale`, `cscale`, `dscale`, `scale-*` options
- Rendering: `sigmoid-upscaling`, `deband`, `deband-*`, `interpolation`, `tscale`, `video-sync`
- Color and tone: `tone-mapping`, `tone-mapping-param`, `target-trc`, `brightness`, `contrast`, `saturation`, `gamma`, `sharpen`
- Audio: `audio-spdif`, `audio-channels`, `audio-normalize-downmix`
- Effects: `deinterlace`, `keep-open`
- GLSL shaders: `glsl-shader*`

**Protected options** affect core playback and are ignored:

- `aid`, `sid`, `vid` (track selection)
- `sub-visibility`, `sub-ass`, `sub-ass-override` (subtitle rendering)
- `sub-delay`, `audio-delay` (sync controls)
- `network-timeout`, `sub-fonts-dir`, `sub-font` (core behavior)

**Blocked options** are rejected for security:

- `script`, `scripts`, `script-opts`, `load-scripts` (script execution)
- `include`, `profile`, `input-conf` (config file manipulation)

<details>
<summary><b>Advanced:</b> unsafe advanced mode</summary>

Enable **Unsafe Advanced mpv Options** to unlock lower-level settings:

- `vo` (video output driver)
- `gpu-context` (GPU backend selection)
- `hwdec` (hardware decoding mode)
- `audio-exclusive` (request exclusive output mode)
- `vf`, `af` (custom video and audio filters)
- `input-ipc-server` (IPC socket endpoint)
- `vd-lavc-*` (decoder options)
- `demuxer-*` and `cache-*` (stream behavior)

**Warning:** these options can break playback or cause instability if misconfigured.

</details>

## SVP (Smooth Video Project) on Windows

Moonfin ships a minimal `libmpv-2.dll` for a smaller download. Normal playback works fine with it. If you use [SVP](https://www.svp-team.com/) for frame interpolation, replace it with a full build that includes vapoursynth support:

1. Download the latest `libmpv-2.dll` from [shinchiro/mpv-winbuild-cmake](https://github.com/shinchiro/mpv-winbuild-cmake/releases) (the ~115 MB `x86_64-v3` build).
2. Replace `libmpv-2.dll` in your Moonfin installation folder (default `C:\Program Files\Moonfin\`).
3. Launch SVP Manager before starting playback in Moonfin.
