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

- **Unified Windows & Android App:** Rebuilt in Kotlin & Compose Multiplatform with the Red Horizon interface (**Auto**, **Horizon**, **Black**, and **Light** themes), a theme-matched Windows startup screen, native Windows 11 DWM titlebar theming, native Windows taskbar progress overlay, Windows System Tray (live aggregate speed, Pause/Resume All, Retry Failed, minimize-to-tray, desktop notifications), opt-in clipboard link watching, and edge-to-edge Android support.
- **Smart Queue, Duplicate Guard & Library Manager:** Live concurrent queue (1–4 transfers) with **Pause / Resume / Cancel / Reorder**, one-click **Retry All Failed**, configurable automatic backoff retries (`Off`, `1×`–`3×`, skipping permanent errors), aggregate speed & queue status filters, inline composer duplicate detection with **Open Existing**, and History filters (**All / Video / Audio / Done / Failed / Missing**), sorting (**Newest / Largest / Title**), on-disk size summary, and **Clean Missing** with **Undo**.
- **Power Media Studio & Library Tools:** Exact per-link **Stream / Format Inspector** (`AV1`, `VP9`, `H.264`, `HEVC`, `OPUS`, `AAC`, FPS, `HDR`, bitrate & size), `--live-from-start`, collapsible secret-redacted **yt-dlp command preview** + optional extra arguments, **Import `.txt`** batch lists, **Copy Failed** URLs, JSON **Backup / Restore**, and History **CSV export**.
- **Accurate Live Speed, ETA & Folder Ergonomics:** Smooth rolling speed/ETA estimation across progressive, HLS, and DASH streams, native Windows 11 "Show in Folder" file selection, and Android **Show in Folder** everywhere with an **Open folder with** picker for installed file managers.
- **In-App App & Engine Updates:** Automatically checks `karlaschao/Fetch-App-Releases` for new Fetch releases on both platforms, plus one-tap `yt-dlp` updates (Stable or Nightly with SHA-256 verification on Windows), Windows in-app `FFmpeg` / `Deno` runtime updates, and one-click redacted diagnostics export.
- **Full `yt-dlp` + `FFmpeg` Engine:** Supports YouTube, 1,700+ sites, playlists/channels (`--flat-playlist` picker + `--download-archive`), and direct HLS (`.m3u8`), DASH (`.mpd`), and progressive streams in `MP4`, `MKV`, `WEBM`, `MOV`, `MP3`, `M4A`, `AAC`, `FLAC`, `WAV`, `OPUS`, and `OGG`.
- **Smart Media & Preset Controls:** One-tap Download Presets (**4K Archive**, **1080p MP4**, **Music FLAC**, **Podcast MP3**, plus custom presets), estimated file sizes per quality, full 4K/1440p MP4 resolution priority, SponsorBlock & chapters (embed/split), subtitles (`Embed` / `.srt`), audio bitrates, filename templates, and per-link clip trimming.
- **Network Controls:** Configurable speed limits, HTTP/SOCKS5 proxy support, Force IPv4, and Android **Wi-Fi only** auto-pause/resume on metered cellular networks.
- **Android Stream Browser & Share-to-Fetch:** Built-in ad/popup blocker, smart `HLS MASTER` stream ranking, Desktop Site toggle, live-cookie **Page** capture, live-preview **Share → Fetch Media** (single and multi-link) with presets, and actionable Open/Folder/Share/Retry background notifications.

## Upgrading from Fetch v1 or v2 (Windows)

`Fetch-vX.Y.Z-Setup.exe` preserves Fetch's Windows application identity (`AppId`). Running the installer upgrades an existing v1 or v2 installation in place, removes old v2 runtime files, and keeps your downloaded media and `%LOCALAPPDATA%\Fetch` data intact.

## Installation Notes

- **Windows:** Windows SmartScreen may show a warning because the installer is not EV code-signed. Verify the SHA-256 hash against `SHA256SUMS.txt` (`Get-FileHash Fetch-vX.Y.Z-Setup.exe -Algorithm SHA256`) before running.
- **Android:** Enable *Install unknown apps* for your browser or file manager when sideloading the APK.

The automatically generated GitHub Source code ZIP/TAR links on release pages contain this release repository's documentation only; Fetch application source is not published here.
