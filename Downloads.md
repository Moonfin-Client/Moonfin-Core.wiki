# Downloads

Media can be downloaded in its **original format** (bit-for-bit copy) or **server-transcoded** to a smaller file before saving. Transcoded downloads use **HEVC (H.265) video + AAC audio in an MP4 container**, which delivers roughly 50% smaller files compared to H.264 at equivalent perceived quality.

## Quality presets

| Preset | Resolution | Video Bitrate | Audio Bitrate | Est. Size/hr |
|--------|-----------|---------------|---------------|--------------|
| Original | Source | Source | Source | Varies |
| High | 1080p | 4 Mbps | 192 kbps | ~1.8 GB |
| Medium | 720p | 2 Mbps | 128 kbps | ~950 MB |
| Low | 480p | 1 Mbps | 96 kbps | ~490 MB |
| Mobile | 360p | 500 kbps | 64 kbps | ~250 MB |

Books and audiobooks always download in their original format.

## Where downloads work

Downloads are available on phones, tablets, desktop, and Android TV. Other TV platforms have no download backend. On Android TV the item page download actions sit behind an opt in toggle in download settings, since a TV is not where most people expect to be saving files, and removable storage is offered as a destination where the device exposes it.

## Queue and progress

Downloads run through a concurrency queue rather than all starting at once, and anything waiting shows a queued state instead of a stalled bar. A transcoded download also shows the server's own transcode progress and an ETA, read from the transcode job the client itself started, so you can see the server working before a single byte arrives.

## Folder layout

Downloaded files are organized automatically:

```
Movies/{Title (Year)}/
TV/{Series}/Season NN/
Music/{Artist}/{Album}/
Audiobooks/{Author}/{Collection}/
Books/{BookName}/
```

## Where files are stored

**Android** downloads are saved under the app's external storage directory (`Android/data/com.moonfin.app/files/Moonfin/`). This uses `getExternalStorageDirectory()`, which provides more space than internal app storage and avoids counting against the device's internal storage quota. If external storage is unavailable, it falls back to the app's internal documents directory.

**iOS** downloads are saved under the app's Documents directory (`Documents/Moonfin/`). This is the standard sandboxed location iOS provides for user-generated content. Files here are included in iCloud/iTunes backups by default and persist across app updates.

**Desktop** downloads are saved under the application support directory by default, but you can configure a custom download path in settings.

## Offline behavior

Resume position tracking, offline subtitle support, and full playback controls work identically for downloaded content. Saved episodes group under their series in Saved Media rather than filling the list one at a time. See [User Guide](User-Guide) for downloading subtitles alongside your media.
