<p align="center"><img src="assets/banner.svg" alt="stream-browser banner" width="100%"></p>

<p align="center">🌐 <a href="README.md">English</a> · <a href="README.ru.md">Русский</a></p>

<h1 align="center">Stream Browser</h1>

<p align="center"><strong>Pre-release Android browser on GeckoView that detects page media and downloads video in the background, including HLS/DASH via yt-dlp.</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Android%2010%2B-3DDC84?style=flat-square&labelColor=1a1b27" alt="Platform: Android 10+">
  <img src="https://img.shields.io/badge/engine-GeckoView-FF7139?style=flat-square&labelColor=1a1b27" alt="Engine: GeckoView">
  <img src="https://img.shields.io/badge/language-Java%20%2B%20C%2B%2B-ED8B00?style=flat-square&labelColor=1a1b27" alt="Language: Java + C++">
  <a href="https://github.com/FoxCoderGit/stream-browser/releases"><img src="https://img.shields.io/github/v/release/FoxCoderGit/stream-browser?style=flat-square&labelColor=1a1b27&color=2ea043" alt="Latest release"></a>
  <a href="https://github.com/FoxCoderGit/stream-browser/stargazers"><img src="https://img.shields.io/github/stars/FoxCoderGit/stream-browser?style=flat-square&labelColor=1a1b27&color=e3b341" alt="GitHub stars"></a>
  <img src="https://img.shields.io/badge/status-pre--release-orange?style=flat-square&labelColor=1a1b27" alt="Status: pre-release">
</p>

<p align="center">
  <a href="https://github.com/FoxCoderGit/stream-browser/releases/tag/v0.3.2"><strong>Download v0.3.2</strong></a> ·
  <a href="https://github.com/FoxCoderGit/stream-browser/releases">Releases</a> ·
  <a href="#-how-it-works">How it works</a> ·
  <a href="https://github.com/FoxCoderGit/stream-browser/issues">Issues</a>
</p>

An Android browser built on GeckoView with built-in media detection and background downloads. The interface uses Material 3 Expressive, and a native C++ core classifies the stream type and computes parallel download ranges.

> ⚠️ **Pre-release:** the current version is [0.3.2, a pre-release](https://github.com/FoxCoderGit/stream-browser/releases/tag/v0.3.2). The release Assets contain an APK for Android 10 and newer on ARM64 and x86-64. This is a debug build for testing.

## ✨ Highlights

| Feature | Description |
| --- | --- |
| 🏠 **Minimal home page** | Google search, local query history and bookmark folders. |
| 🎬 **“Media” menu** | Shows the current video, the confirmed source and the expected result. When the video changes, an already-open menu updates too. |
| ⬇️ **Background downloads** | Direct files download in the background, with parallel ranges and resume when the server provides a stable ETag. |
| 📺 **HLS / DASH support** | HLS, DASH and download-by-page-URL are handled through yt-dlp and FFmpeg. Stream availability depends on the site and playback method. |
| 📁 **Predictable storage** | Files are saved to `Download/StreamBrowser`. For the download queue, session context is stored locally in encrypted form. |
| ⚙️ **Native core** | A C++ core classifies media and computes parallel download ranges. |

## 🚀 Install

Download the APK from the [v0.3.2 pre-release](https://github.com/FoxCoderGit/stream-browser/releases/tag/v0.3.2) Assets. Requirements: **Android 10 or newer, ARM64 or x86-64**. Note that this is a debug build for testing, not a stable release.

## 🏗️ How it works

```mermaid
flowchart LR
    A[Web page in GeckoView] --> B{Media detected}
    B -->|Direct file| C[Native C++ core:<br/>classify + parallel ranges]
    B -->|HLS / DASH / page URL| D[yt-dlp + FFmpeg]
    B -->|blob: only, source unconfirmed| E[“Download by page URL” action]
    C --> F[Background download<br/>resume via stable ETag]
    D --> F
    E --> D
    F --> G[(Download/StreamBrowser)]
```

The patch runs inside GeckoView. For sites where the player only exposes a `blob:` URL and the link to the network stream is not confirmed, a separate “Download by page URL” action is available. Downloading DRM-protected streams is not supported.

### Project layout

| Path | Purpose |
| --- | --- |
| `app/src/main/java/` | Browser UI, bookmarks, background jobs, transport and file saving |
| `app/src/main/cpp/` | Media classification and download-range calculation |
| `gecko/` | GeckoView patch, player observation and binary-dependency provenance |
| `tools/` | Dependency preparation, build and APK verification |

## 🛠️ Build from source

Requirements: JDK 21, Python 3, Android SDK 37.2, NDK 27.2.12479018 and CMake 3.22.1. The Android SDK path can be set via `ANDROID_HOME` or a `local.properties` file.

```powershell
python tools/prepare_gecko.py
python tools/prepare_runtime.py
.\gradlew.bat :app:assembleDebug :app:testDebugUnitTest :app:lintDebug
```

The APK appears in `app/build/outputs/apk/debug/`. On Windows with Cyrillic characters in the path, use `tools/build.ps1`: it builds the project in a temporary folder with a Latin path and returns the APK to `artifacts/`. JNI test commands and dependency details are in [BUILDING.txt](BUILDING.txt).

## ⚠️ Limitations and status

- **Pre-release / debug build** (v0.3.2) intended for testing.
- Stream availability depends on the site and playback method; HLS/DASH handling goes through yt-dlp and FFmpeg.
- Resume requires the server to provide a stable ETag.
- DRM-protected streams are not supported.
- Where the player only exposes `blob:` and the network source is unconfirmed, use the separate “Download by page URL” action.

## ❓ FAQ

**Where do downloads go?**
To `Download/StreamBrowser`. Download-queue session context is stored locally in encrypted form.

**Can it download DRM-protected video?**
No, downloading DRM streams is not supported.

**Is this a stable release?**
No — v0.3.2 is a pre-release debug build for testing, for Android 10+ on ARM64 and x86-64.

## 📄 Licenses

The project's own code is not yet published under an open license. GeckoView, Material Symbols and the downloader components are under their own licenses. Provenance and terms are collected in [THIRD_PARTY.txt](THIRD_PARTY.txt).

---

### More projects by FoxCoderGit

- [AstraGram](https://github.com/FoxCoderGit/AstraGram) — unofficial Telegram client for Android with Python plugins and yt-dlp downloads.
- [video-downloader-bot](https://github.com/FoxCoderGit/video-downloader-bot) — self-hosted Telegram bot for downloading videos via yt-dlp.
- [apk-inspector](https://github.com/FoxCoderGit/apk-inspector) — inspect APK files locally in your browser, no upload.
- [mymusik](https://github.com/FoxCoderGit/mymusik) — Android music player with on-device ONNX recommendations.
