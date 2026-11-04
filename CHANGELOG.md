# Changelog

## 1.0.0 — Stable desktop release

- Fixed live download progress parsing for both Xovra-formatted and standard yt-dlp output, including speed, ETA, and byte-count fallbacks.
- Reused robust source progress reporting for link-based clips and media tools.
- Removed misleading progress slivers from jobs waiting in the queue.
- Reduced and standardized page title sizes across desktop and mobile layouts.
- Kept the existing video clipper, short GIF export, compression, conversion, and audio extraction tools available.
- Preserved local history, four-item home recents, and single-job media processing to limit resource use.

Windows packages are unsigned in this release. Use the checksum file published with the release to verify downloads.
