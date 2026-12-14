# Xovra — Video URL Downloader

Xovra is a free, ad-free video URL downloader and media utility for Windows, Linux, and Android. Paste a supported video or audio URL to check available formats and download it. On desktop, you can also clip videos, convert or compress files, and extract audio. Xovra has zero ads.

## Source availability

This source is published for inspection only; Xovra is not an open-source project. All rights reserved. No license is granted to use, modify, redistribute, or incorporate this code beyond the limited rights provided by GitHub's Terms of Service for viewing and forking public repositories. Contact the project owner for other permissions.

## Download

Download the latest desktop version (currently 1.0.8) from [GitHub Releases](https://github.com/Diaxo1/Xovra-video-downloader-/releases/latest).

- **Windows x64:** use the latest `Xovra-<version>-Setup.exe` branded installer or the matching `.msi` package.
- **Linux x64:** use `.deb` for Debian or Ubuntu, or `.rpm` for Fedora and other RPM-based distributions.
- **Android:** download `Xovra-Android-0.1.4.apk` from the [stable Android release](https://github.com/Diaxo1/Xovra-video-downloader-/releases/tag/android-v0.1.4). Install it over stable Android 0.1.3. Remove the earlier debug preview first. See [android-app](android-app/README.md) for feature limits.

Desktop installs from 0.1.2 and newer can be upgraded with the newer installer. If you have a 0.1.1 install, uninstall it first.

Current Windows builds are unsigned and may show an Unknown Publisher or SmartScreen warning. Check that the installer came from this repository before running it.

## App updates

The installed desktop app checks GitHub Releases for a newer version when it starts. If one is available, Xovra shows a notice with a link to download it. Updates are not installed silently: download the matching Windows or Linux package and run/install it to upgrade. Your downloaded media and local history stay on your device.

The version check requests public release information from GitHub only; it does not send your links or media.

## The desktop media engine is included

The desktop installers bundle the matching yt-dlp, Deno JavaScript runtime, FFmpeg, and FFprobe programs. They are installed with Xovra, so you do not need Node.js, a separate engine setup, or a system-wide FFmpeg installation.

Xovra processes media on your computer. It does not send media files through an Xovra server. Downloads are saved under `Downloads/Xovra`.

## Use Xovra

1. Install and open Xovra.
2. Paste a supported media link in Analyzer, or select a file in Media tools.
3. Choose MP4 or WebM and a quality, or use a tool, then save the result.

Available formats depend on the source. If YouTube requires your account, open Settings → YouTube sign-in, sign in through your regular browser, choose that browser in Xovra, and select **Check sign-in**. If Windows blocks Xovra from reading Brave's encrypted cookies, import a Netscape-format cookies file exported from YouTube. Xovra keeps only YouTube-domain cookies in memory while it is open, verifies whether YouTube recognizes the session, and removes its temporary file after each request. Reimport after restarting Xovra. A cookie file grants access to your account: never share it or upload it. Xovra never asks for your password. Sign-in does not bypass DRM or grant permission to download; only save media you are allowed to use.

## Included desktop tools

- Analyze a media link and choose among available video and audio formats.
- Download in the selected MP4 or WebM container without re-encoding; incompatible source codecs produce a clear message instead of silently switching to MKV.
- Clip a section from a public video link or a file, or export a short loop as a GIF.
- Compress or convert video to MP4, WebM, MOV, or MKV.
- Extract audio as MP3, M4A, Opus, WAV, or FLAC.
- View download and recent-link history.

## Third-party software

The desktop app includes yt-dlp, FFmpeg, and FFprobe. Their notices and any license files supplied with a release are included with the application. FFmpeg redistribution terms depend on the exact bundled build; see the included notice file for build details and source links. Android third-party components are listed in [android-app/THIRD-PARTY-NOTICES.md](android-app/THIRD-PARTY-NOTICES.md).
