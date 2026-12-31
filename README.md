# Fetch Releases

**Any stream. Anywhere. Saved your way.**

Fetch v3 is a unified **Windows + Android** video, audio, and streaming-URL downloader powered by `yt-dlp` and `FFmpeg`.

This public repository contains **release information and verified downloads only**. Fetch source code and build configuration are maintained in a separate private repository.

## Download Fetch v3

Get the latest release from the [latest release page](https://github.com/karlaschao/Fetch-App-Releases/releases/latest):

| Platform | File | Notes |
| :--- | :--- | :--- |
| **Windows 10 / 11 (64-bit)** | `Fetch-vX.Y.Z-Setup.exe` | Recommended installer. Upgrades Fetch v1, v2, and v3 in place while keeping your downloads and settings. |
| **Windows 10 / 11 (Portable)** | `Fetch-vX.Y.Z-windows-portable.zip` | Extract anywhere and run `Fetch.exe` (includes bundled `yt-dlp`, `FFmpeg`, `FFprobe`, and `Deno`). |
| **Android 7.0+ (Modern phones)** | `Fetch-vX.Y.Z-android-arm64-v8a.apk` | Recommended for most modern Android devices (smaller download). |
| **Android 7.0+ (Universal)** | `Fetch-vX.Y.Z-android-universal.apk` | Fallback APK for older 32-bit ARM or x86_64 Android devices. |
| **Checksums** | `SHA256SUMS.txt` | SHA-256 verification digests for every file in the release. |

## Highlights in Fetch v3

- **Unified Windows & Android App:** Rebuilt in Kotlin & Compose Multiplatform with the Red Horizon interface (**Horizon**, **Black**, and **Light** themes), native Windows 11 DWM titlebar theming, and edge-to-edge Android support.
- **Full `yt-dlp` + `FFmpeg` Engine:** Supports YouTube, 1,700+ sites, and direct HLS (`.m3u8`), DASH (`.mpd`), and progressive streams in `MP4`, `MKV`, `WEBM`, `MOV`, `MP3`, `M4A`, `AAC`, `FLAC`, `WAV`, `OPUS`, and `OGG`.
- **Live Concurrent Queue & Recovery:** Add new links while downloads are running, run 1–4 simultaneous transfers, pause/resume/cancel jobs individually via `--continue`, and recover interrupted queues after restarts.
- **Smart Media Controls:** Estimated file sizes per quality, full 4K/1440p MP4 resolution priority (with an optional H.264 compatibility toggle), embedded or sidecar `.srt` subtitles, and per-link clip time-range trimming.
- **Android Stream Browser & Share-to-Fetch:** Intercept hidden `.m3u8`/`.mpd`/`.mp4` streams with live headers/cookies, share links straight from YouTube/TikTok/Instagram/browsers into the live-preview Quick Fetch sheet, and get actionable Open/Share/Retry background notifications.
- **One-Tap `yt-dlp` Updates:** Update `yt-dlp` (Stable or Nightly) directly from Settings with SHA-256 integrity checks on Windows.

## Upgrading from Fetch v1 or v2 (Windows)

`Fetch-vX.Y.Z-Setup.exe` preserves Fetch's Windows application identity (`AppId`). Running the installer upgrades an existing v1 or v2 installation in place, removes old v2 runtime files, and keeps your downloaded media and `%LOCALAPPDATA%\Fetch` data intact.

## Installation Notes

- **Windows:** Windows SmartScreen may show a warning because the installer is not EV code-signed. Verify the SHA-256 hash against `SHA256SUMS.txt` (`Get-FileHash Fetch-vX.Y.Z-Setup.exe -Algorithm SHA256`) before running.
- **Android:** Enable *Install unknown apps* for your browser or file manager when sideloading the APK.

The automatically generated GitHub Source code ZIP/TAR links on release pages contain this release repository's documentation only; Fetch application source is not published here.
