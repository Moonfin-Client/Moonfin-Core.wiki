# Downloads

Save movies, shows, music, and books onto your device and play them with no internet connection. You can keep the original file, or let the server shrink it first so it takes less space.

## Picking a quality

**Original** downloads the exact file from your server. It gives the best quality and the biggest file.

The other presets ask the server to convert the file to a smaller one before it downloads:

| Preset | Resolution | Approximate size per hour |
|--------|-----------|---------------------------|
| Original | Source | Varies |
| High | 1080p | ~1.8 GB |
| Medium | 720p | ~950 MB |
| Low | 480p | ~490 MB |
| Mobile | 360p | ~250 MB |

Books and audiobooks always download in their original format.

<details>
<summary><b>Advanced:</b> what the presets encode</summary>

Transcoded downloads use HEVC (H.265) video and AAC audio in an MP4 container. Compared with H.264, this gives files roughly 50% smaller at the same perceived quality.

| Preset | Video bitrate | Audio bitrate |
|--------|---------------|---------------|
| High | 4 Mbps | 192 kbps |
| Medium | 2 Mbps | 128 kbps |
| Low | 1 Mbps | 96 kbps |
| Mobile | 500 kbps | 64 kbps |

</details>

## Where downloads work

Downloads work on phones, tablets, desktop, and Android TV. The other TV platforms can't download.

On Android TV, the download buttons are off by default. Turn them on in the download settings. A TV that has removable storage can also save to it.

## Watching a download

Downloaded items play with the same controls as streamed ones. Your resume position is tracked, and downloaded subtitles work offline. Saved episodes group under their series in Saved Media.

To download subtitles alongside your media, see the [User Guide](User-Guide).

<details>
<summary><b>Advanced:</b> the download queue</summary>

Downloads run through a concurrency queue rather than all starting at once. Anything waiting shows a queued state instead of a stalled bar.

A transcoded download also shows the server's own transcode progress and an ETA, read from the transcode job the client started. So you can see the server working before the first byte arrives.

</details>

## Where the files go

Downloads are organized into folders automatically:

```
Movies/{Title (Year)}/
TV/{Series}/Season NN/
Music/{Artist}/{Album}/
Audiobooks/{Author}/{Collection}/
Books/{BookName}/
```

On desktop you can set a custom download folder in settings.

<details>
<summary><b>Advanced:</b> exact storage paths</summary>

**Android** saves under the app's external storage directory, `Android/data/org.moonfin.androidtv/files/Moonfin/`. External storage gives more space than internal app storage and doesn't count against the internal storage quota. If external storage isn't available, the app falls back to its internal documents directory.

**iOS** saves under the app's Documents directory, `Documents/Moonfin/`. This is the standard sandboxed location for user content. Files there are included in iCloud and iTunes backups by default and survive app updates.

**Desktop** saves under the application support directory by default. You can change this in settings.

</details>
