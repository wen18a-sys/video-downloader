# Changelog

This file records user-visible changes in GitHub releases. Installers for each version are available on [Releases](https://github.com/wen18a-sys/video-downloader/releases).

> English | [简体中文](CHANGELOG.md)

## v3.6.11 — 2026-12-21

**Fixes**

- Fixed YouTube SABR fallback downloads in the release build (where remote plugins are stripped) failing because of a plugin dependency.
- Compatibility for older clients without the new shared runtime: they can now load the new YouTube plugin and select formats normally.
- Fixed old runtimes continuing to reference the first-loaded parsing functions after a hot update; reloads now take effect immediately.
- Updated the open-source license bundle with the Node.js 22.23.4 runtime and bundled npm dependencies (`licenses/node_pot`).

**Other**

- Renamed internal codec / ranking helpers to neutral names without the `ytdlp` prefix (rename only; no runtime dependency).
- Updated the user manual to v3.6.11.

## v3.6.10 — 2026-12-21

**YouTube**

- Signed-in on-demand playback now prefers the TV client: direct 4K / 8K links, MP4 first, with quality and format ranking aligned with yt-dlp.
- Subtitle fix: `exp=xpe` subtitles that require a PO Token now fall back to captions from the TV response.
- Format selection now filters the unrecognized IAMF audio track (itag 773) and keeps AAC 140 by default.

**Extension and logs**

- The browser extension no longer pre-mints or waits for PO Tokens, making sending faster; the desktop app mints one only when needed.
- Download logs now include timestamps for easier troubleshooting.

## v3.6.9 — 2026-12-19

- Improved YouTube SABR / UMP streaming downloads, supporting high resolutions including 4K / 8K.
- Bundled a Node.js runtime for poToken minting in SABR sessions.

## v3.2.1 — 2026-08-12

- Fixed the file naming logic (prefer the title; avoid numeric CDN file names).
- Restored the highest-quality download from the Xinpianchang player manifest.
- Update check now compares version numbers and no longer suggests downgrades.
- Documentation formatting changes.

## v3.2.0 — 2026-08-11

- Added automatic update checks in the client.
- Fixed `.exe` downloads being misnamed as `.mp4`.

## v3.1.0 — 2026-08-06

- Early release: support for YouTube, Bilibili, Youku, Douyin and other platforms; 4K / 8K HD video downloads; one-click sending from the browser extension; server-side license verification.

---

For older release information (if any), see [All releases](https://github.com/wen18a-sys/video-downloader/releases).
