# Changelog

## 1.1.1 — Public links before browser sign-in

- Analyzes and downloads public links without reading browser cookies, even when a sign-in browser is selected in Settings.
- Reads the selected browser profile only after a source reports that the link requires a signed-in session.

## 1.1.0 — Source reliability and Instagram support

- Updates desktop installer builds to the latest stable yt-dlp and its included browser-impersonation dependency, improving anonymous extraction for public Instagram posts and other protected source APIs.
- Adds optional, in-memory Netscape cookies for supported sites. Xovra filters cookies by source domain and removes the temporary cookie file after each request.
- Replaces generic source-analysis failures with clearer messages for Instagram empty responses, sign-in requirements, rate limits, unsupported links, and missing media.
- Updates Android to yt-dlp 2026.12.12 and adds curl-cffi for public Instagram extraction on arm64 phones and x86_64 emulators.

## 1.0.9 — YouTube extraction runtime

- Bundles and checksum-verifies Deno on Windows and Linux, then configures yt-dlp to use it for YouTube JavaScript challenges.
- Handles both checksum-file formats published for Deno platform archives.
- Includes the YouTube cookies.txt import added in 1.0.7 for browser decryption failures.

## 1.0.8 — YouTube format extraction fix

- Bundled and checksum-verified Deno, the JavaScript runtime required by current yt-dlp YouTube extraction.
- Configured the engine to use the bundled runtime on YouTube analysis and download requests.
- Kept the YouTube cookie import added in 1.0.7 for Windows browser-decryption failures.

## 1.0.7 — Brave YouTube cookie import

- Added a local import option for Netscape-format YouTube cookies when Windows blocks browser cookie decryption.
- Filters imported cookie files to YouTube domains, checks whether YouTube recognizes the session, and keeps the session in memory only while Xovra is open.
- Writes a short-lived local cookie file only while a YouTube request runs, then removes it; added a Settings action to clear the imported session.

## 1.0.6 — YouTube sign-in check

- Added a YouTube browser-session check in Settings, with clear guidance when the selected browser profile cannot be read.
- Added an Open YouTube shortcut to the system browser; Xovra checks for sign-in cookies locally and deletes its temporary check file.
- Kept account passwords out of Xovra and preserved the existing browser-cookie flow for downloads.

## 1.0.2 — Stable cross-platform patch

- Includes the long-download, progress, FFmpeg resource, and typography fixes from 1.0.1.
- Release builds use the read-only Actions token for the public yt-dlp release lookup to avoid GitHub API rate limits.


## 1.0.1 — Large download and resource fixes

- Long-running yt-dlp jobs no longer fail when cumulative progress output exceeds the diagnostic buffer limit.
- Video downloads prefer MP4 when available and keep the source format otherwise, avoiding unnecessary full-video re-encoding.
- FFmpeg thread and filter-worker counts are bounded for merge, clip, GIF, and conversion tasks.
- Download jobs enter a visible starting state immediately and report worker errors as failed jobs instead of leaving them queued.
- Reduced page titles further across desktop and mobile.


## 1.0.0 — Stable desktop release

- Fixed live download progress parsing for both Xovra-formatted and standard yt-dlp output, including speed, ETA, and byte-count fallbacks.
- Reused robust source progress reporting for link-based clips and media tools.
- Removed misleading progress slivers from jobs waiting in the queue.
- Reduced and standardized page title sizes across desktop and mobile layouts.
- Kept the existing video clipper, short GIF export, compression, conversion, and audio extraction tools available.
- Preserved local history, four-item home recents, and single-job media processing to limit resource use.

Windows packages are unsigned in this release. Use the checksum file published with the release to verify downloads.
