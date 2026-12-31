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

- **Unified Windows & Android App:** Rebuilt in Kotlin & Compose Multiplatform with the Red Horizon interface (**Auto**, **Horizon**, **Black**, and **Light** themes), a theme-matched Windows startup screen, native Windows 11 DWM titlebar theming, Windows System Tray + minimize-to-tray + desktop notifications, opt-in clipboard link watching, and edge-to-edge Android support.
- **In-App App & Engine Updates:** Automatically checks `karlaschao/Fetch-App-Releases` for new Fetch releases on both platforms, plus one-tap `yt-dlp` updates (Stable or Nightly) with SHA-256 integrity verification on Windows and one-click redacted diagnostics export.
- **Full `yt-dlp` + `FFmpeg` Engine:** Supports YouTube, 1,700+ sites, playlists/channels (`--flat-playlist` picker + `--download-archive`), and direct HLS (`.m3u8`), DASH (`.mpd`), and progressive streams in `MP4`, `MKV`, `WEBM`, `MOV`, `MP3`, `M4A`, `AAC`, `FLAC`, `WAV`, `OPUS`, and `OGG`.
- **Live Concurrent Queue & Recovery:** Add new links while downloads are running, run 1–4 simultaneous transfers, pause/resume/cancel jobs individually via `--continue`, and recover interrupted queues after restarts.
- **Smart Media & Preset Controls:** One-tap Download Presets (**4K Archive**, **1080p MP4**, **Music FLAC**, **Podcast MP3**, plus custom presets), estimated file sizes per quality, full 4K/1440p MP4 resolution priority, SponsorBlock & chapters (embed/split), subtitles (`Embed` / `.srt`), audio bitrates, filename templates, and per-link clip trimming.
- **Network Controls:** Configurable speed limits, HTTP/SOCKS5 proxy support, Force IPv4, and Android **Wi-Fi only** auto-pause/resume on metered cellular networks.
- **Android Stream Browser & Share-to-Fetch:** Built-in ad/popup blocker, smart `HLS MASTER` stream ranking, Desktop Site toggle, live-cookie **Page** capture, live-preview **Share → Fetch Media** with presets, and actionable Open/Share/Retry background notifications.
- **One-Tap `yt-dlp` Updates:** Update `yt-dlp` (Stable or Nightly) directly from Settings with SHA-256 integrity checks on Windows.

## Upgrading from Fetch v1 or v2 (Windows)

`Fetch-vX.Y.Z-Setup.exe` preserves Fetch's Windows application identity (`AppId`). Running the installer upgrades an existing v1 or v2 installation in place, removes old v2 runtime files, and keeps your downloaded media and `%LOCALAPPDATA%\Fetch` data intact.

## Installation Notes

- **Windows:** Windows SmartScreen may show a warning because the installer is not EV code-signed. Verify the SHA-256 hash against `SHA256SUMS.txt` (`Get-FileHash Fetch-vX.Y.Z-Setup.exe -Algorithm SHA256`) before running.
- **Android:** Enable *Install unknown apps* for your browser or file manager when sideloading the APK.

The automatically generated GitHub Source code ZIP/TAR links on release pages contain this release repository's documentation only; Fetch application source is not published here.
