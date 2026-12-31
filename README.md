# Sonora

**Audition samples, stems and sound effects on Windows and macOS.** Open a folder, listen in place and drag a selected clip into your DAW. Sonora Free works with local drives and network shares without a library import.

[Download][latest-release] · [What’s new in 1.1.2](CHANGELOG.md) · [English manual](https://sonora-player.github.io/Sonora/guide/en.html) · [中文手册](https://sonora-player.github.io/Sonora/guide/) · [Website](https://sonora-player.github.io/Sonora/) · [Support Sonora](#support-sonora)

**中文版速览**　打开文件夹即可试听。Windows 1.1.2 修复了 NAS 音频能播放却无法从文件列表拖出的问题。支持 WavPack（`.wv`）和跨会话波形缓存。使用 NAS 时，建议在 **偏好设置 → 高级 → 波形缓存** 中选择本机 SSD。[下载最新版][latest-release] · [macOS 1.0.10][mac-release] · [更新日志](CHANGELOG.md)

![Sonora 1.1.1 with a WavPack file, Cue points, waveform and loudness meters](docs/assets/hero.png)

*Sonora Free 1.1.1 in dark mode. The folders, waveform and meter values use demonstration data.*

## Download

Choose a file under **Assets**. The `*` in each name stands for the version number. Version 1.1.2 is available for Windows. The latest Mac build is [1.0.10][mac-release] and does not yet include the new waveform cache or WavPack support.

| Platform | File | How to use it |
| --- | --- | --- |
| Windows x64 | [`Sonora_*_x64-setup.exe`][latest-release] | Install for the current user with audio file associations |
| Windows x64 | [`Sonora_*_portable.exe`][latest-release] | Run the executable directly. Preferences and cache still use local user storage |
| macOS Universal | [`Sonora_*_universal.dmg`][mac-release] | Open the disk image and drag Sonora to Applications. Supports Apple silicon and Intel |

[latest-release]: https://github.com/sonora-player/Sonora/releases/latest
[mac-release]: https://github.com/sonora-player/Sonora/releases/tag/v1.0.10

Windows builds are unsigned and macOS builds are not yet notarized. Download from the official release page and compare the SHA-256 checksum with the one published for your file before opening it.

## What’s new in 1.1.2

**Windows file drag from a NAS.** Drag one or more files from a mapped drive or UNC share into Explorer or an audio editor that accepts file drops. Sonora preserves the original paths and leaves the clipboard alone. The receiving app needs access to the share. If a drag cannot start, check the status bar.

### Also included from 1.1.1

- **Persistent waveform overviews** ([#1](https://github.com/sonora-player/Sonora/issues/1)). Reopen a file after restarting Sonora and reuse its overview. This is especially useful for large multichannel recordings on a NAS.
- **WavPack playback** ([#2](https://github.com/sonora-player/Sonora/issues/2)). Open PCM `.wv` files, view individual channel peaks, seek, measure loudness and export a selection.
- **Playback and editing fixes** include mono and stereo Opus decoding, more accurate channel counts and durations in containers, complete MP3 and AAC clip endings, and safer batch renames. [Full changelog](CHANGELOG.md)

### Using a NAS or a large sample folder

1. Open a file and let Sonora generate its overview once. Caching is on by default.
2. Go to **Preferences → Advanced → Waveform cache** to choose a local SSD, check disk use, clear the current cache or turn caching off.
3. Reopen the same path. A change to file size or timestamps triggers a rebuild. If an editor preserves all of these attributes, clear the cache to force a refresh.

Sonora stores overview data in its own `Sonora-Waveforms-v1` subfolder and periodically trims older entries toward a 512 MiB target. Changing folders leaves the previous cache in place. The cache contains no playable audio. Playback, detailed zoom and loudness analysis can still read the source file.

File-list loudness scanning skips audio files over 200 MiB. You can still play them and reuse their waveforms. For less background traffic on a NAS, keep **Analyze Visible Rows** selected or hide all loudness columns.

## Quick start

- **Browse** with **File → Open Folder** or drop a folder onto the window. Choose single-click (SCM) or double-click (DCM) playback. Keep Position lets you compare takes at the same point.
- **Listen and inspect** with A–B looping, Cue points, spectrum views, peak levels and LUFS metering. Next and Previous follow the current file-list order.
- **Edit a clip** by dragging on the waveform. Set fades and export or drag the clip to another app. Switching files clears the active selection.
- **Organize files** with batch rename, conversion and CSV export. Use **Help → User Manual (online)** for the web guide or **Help → About Sonora → Open full manual** for the bundled copy.

## Supported formats

| Input | Extensions | Notes |
| --- | --- | --- |
| Wave / Broadcast Wave | `.wav` `.wave` `.bwf` | Includes supported multichannel PCM and BWF metadata |
| AIFF / AIFF-C | `.aif` `.aiff` `.aifc` | Depends on the audio encoding |
| WavPack | `.wv` | Modern PCM streams, including multichannel and hybrid files |
| FLAC / MP3 | `.flac` `.mp3` | Lossless FLAC and MPEG Layer III |
| Ogg Vorbis / Opus | `.ogg` `.opus` | Opus playback supports mono and stereo |
| AAC / ALAC | `.aac` `.m4a` `.mp4` | AAC or Apple Lossless in a supported container |
| Core Audio Format | `.caf` | Supported audio encodings only |
| NCM | `.ncm` | Requires a supported audio stream |
| Video containers | `.mp4` `.m4v` `.mkv` `.webm` `.mov` | Plays a supported audio track only |

For hybrid WavPack, open `take.wv` and keep its matching `take.wvc` correction file beside it. The `.wv` plays on its own with lossy audio. In Sonora, renaming, copying or moving a paired recording keeps its recognized correction file with it. If you use another app, keep both files together with matching names.

**Export** supports WAV, floating-point WAV, MP3, Ogg Vorbis and AAC. WavPack encoding, legacy WavPack 1–3, DSD, APE, TTA, WMA, MIDI, tracker modules, AMR and Musepack are unsupported.

## Support Sonora

**Sponsor the project** · **支持 Sonora 开发**

Sonora Free is free to use. If it helps your work, voluntary support keeps
development and maintenance going.

| Channel | Region | Link |
| --- | --- | --- |
| Ko-fi | International | [ko-fi.com/sonoraaudio](https://ko-fi.com/sonoraaudio) |
| 爱发电 | 中国大陆 | [afdian.com/a/sonoraaudio](https://afdian.com/a/sonoraaudio) |

[Support Sonora on the website](https://sonora-player.github.io/Sonora/#support)

> Support is entirely voluntary and does not purchase software ownership,
> priority technical support, or any specific feature commitment.
>
> 赞助完全自愿，不代表购买软件所有权、优先技术支持或特定功能承诺。

## Feedback and roadmap

Report bugs or suggest features in [GitHub Issues](https://github.com/sonora-player/Sonora/issues). Include the Sonora version, operating system, audio format and steps to reproduce the problem. See the [roadmap](ROADMAP.md) for future plans.

## License

The [Sonora Freeware License](LICENSE) covers the official binaries. This public repository hosts documentation and releases. The application source is private.
