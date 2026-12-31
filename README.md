# Sonora

**Audition samples, stems and sound effects on Windows and macOS.** Open a folder, listen in place and drag a selected clip into your DAW. Sonora Free works with local drives and network shares without a library import.

[Windows 1.1.2][latest-release] · [Mac 1.1.2][mac-dmg] · [What’s new](CHANGELOG.md) · [English manual](https://sonora-player.github.io/Sonora/guide/en.html) · [中文手册](https://sonora-player.github.io/Sonora/guide/) · [Website](https://sonora-player.github.io/Sonora/) · [Support Sonora](#support-sonora)

**中文版速览**　打开文件夹即可试听。Windows 1.1.2 修复了从 NAS 拖出音频文件的问题。macOS 1.1.2 可从已挂载的共享目录多选拖出音频。从访达打开单个文件时会先播放，再补全同目录列表。两端均支持 WavPack 和跨会话波形缓存。使用 NAS 时，建议在 **偏好设置 → 高级 → 波形缓存** 中选择本机 SSD。Mac 版采用 ad-hoc 签名，未经 Apple 公证。请先核对校验值，再把 Sonora 拖入「应用程序」。

[Windows 下载][latest-release] · [Mac 通用版 1.1.2][mac-dmg] · [Mac 校验文件][mac-sha] · [安装说明](https://sonora-player.github.io/Sonora/guide/#mac) · [更新日志](CHANGELOG.md)

![Sonora 1.1.1 with a WavPack file, Cue points, waveform and loudness meters](docs/assets/hero.png)

*Sonora Free 1.1.1 in dark mode. The folders, waveform and meter values use demonstration data.*

## Download

Choose the installer or portable executable for Windows. The [Mac 1.1.2 release][mac-release] includes one Universal disk image for Apple silicon and Intel.

| Platform | File | How to use it |
| --- | --- | --- |
| Windows x64 | [`Sonora_*_x64-setup.exe`][latest-release] | Install for the current user with audio file associations |
| Windows x64 | [`Sonora_*_portable.exe`][latest-release] | Run the executable directly. Preferences and cache still use local user storage |
| macOS 11+ · Apple silicon and Intel | [`Sonora_1.1.2_universal.dmg`][mac-dmg] · [SHA-256][mac-sha] | Open the disk image and drag Sonora to Applications |

[latest-release]: https://github.com/sonora-player/Sonora/releases/latest
[mac-release]: https://github.com/sonora-player/Sonora/releases/tag/v1.1.2
[mac-dmg]: https://github.com/sonora-player/Sonora/releases/download/v1.1.2/Sonora_1.1.2_universal.dmg
[mac-sha]: https://github.com/sonora-player/Sonora/releases/download/v1.1.2/Sonora_1.1.2_universal.dmg.sha256

Verify your download against its matching SHA-256 file. Windows builds are unsigned. Mac 1.1.2 has an ad-hoc signature and has not been notarized by Apple. If macOS blocks the first launch, confirm the source and checksum before reviewing [Apple’s guidance](https://support.apple.com/en-us/102445). [Mac installation guide](https://sonora-player.github.io/Sonora/guide/en.html#mac)

## What’s new

### Windows 1.1.2

**Windows file drag from a NAS.** Drag one or more files from a mapped drive or UNC share into Explorer or an audio editor that accepts file drops. Sonora preserves the original paths and leaves the clipboard alone. The receiving app needs access to the share. If a drag cannot start, check the status bar.

### Mac 1.1.2

- Mount a share in Finder and drag one or more tracks into Finder or a compatible editor. The receiving app needs access to the share. Sonora keeps the selection order, includes matching WavPack correction files and leaves the clipboard intact.
- Open a file from Finder and start playback while Sonora lists the rest of the folder. After reconnecting to a share, press ⌘R to refresh.
- If GitHub limits update checks, Sonora can find the verified Mac release through the official site.

### Mac playback and shortcuts

- Press ⌘↑ for the parent folder and ⌘ + comma for Preferences.
- Switching between mono and surround recordings on a fixed stereo Core Audio device avoids unnecessary restarts of the audio stream.
- Check for Updates finds a compatible Mac download even if the latest Windows build has a different version number.

### Included on both platforms since 1.1.1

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
