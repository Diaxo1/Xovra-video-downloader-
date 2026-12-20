# Android third-party notices

Xovra Android bundles these components:

- **yt-dlp** — distributed under The Unlicense. Source: https://github.com/yt-dlp/yt-dlp
- **curl-cffi** — browser-like TLS request support for sources which require it, distributed under the MIT License. Source: https://github.com/lexiforest/curl_cffi. Android wheels are obtained from https://pypi.flet.dev.
- **Chaquopy** — Python SDK for Android, distributed under the MIT License. Source: https://github.com/chaquo/chaquopy
- **CPython** — Python runtime and standard library, distributed under the Python Software Foundation License. Source: https://www.python.org/downloads/source/
- **AndroidSVG** — SVG renderer for the native Figma icons, distributed under the Apache License 2.0. Source: https://github.com/BigBadaboom/androidsvg

The Android build does not bundle FFmpeg or the GPL-licensed `youtubedl-android` wrapper. The first Android version only offers formats that can be saved as a single file without merging or transcoding. Include the complete upstream license texts with every distributable Android package before public release.
