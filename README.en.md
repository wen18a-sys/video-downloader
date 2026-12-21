<div align="center">

<img src="docs/assets/icon.png" width="96" height="96" alt="DownVid icon">

# DownVid · 清夜视频下载助手

**A simple, reliable Windows video downloader.**

[![Latest release](https://img.shields.io/github/v/release/wen18a-sys/video-downloader?style=flat-square&label=release)](https://github.com/wen18a-sys/video-downloader/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-2563eb?style=flat-square&logo=windows&logoColor=white)](#system-requirements)
[![Website](https://img.shields.io/badge/website-downvid.cn-16a34a?style=flat-square&logo=googlechrome&logoColor=white)](https://downvid.cn)
[![License](https://img.shields.io/badge/license-Custom%20shared%20software-6b7280?style=flat-square)](LICENSE_en.txt)

[English](README.en.md) | [简体中文](README.md) · [Website](https://downvid.cn) · [Download](https://downvid.cn/download) · [Changelog](CHANGELOG.en.md) · [Documentation](docs/README.en.md)

</div>

---

DownVid is a Windows video downloader. Use the browser extension to send the page you are viewing to the desktop app with one click, or simply paste a link. Pick a quality, then let DownVid download and merge the file for you.

Besides web videos and live streams, it also supports common files such as EXE / RAR / ZIP / AI models, BT / magnet links, and Baidu Netdisk, Quark Netdisk and Xunlei Netdisk share pages.

> This repository is the official home for **Windows builds, documentation and release notes**. The application itself is closed-source shared software and is **not an open-source project**. It can be tried for free; a license is required for continued use.

## Highlights

- **100+ sites** — YouTube, Bilibili, Douyin, Kuaishou, Youku and more. Mobile share links from Douyin / Kuaishou can also be pasted into the desktop app.
- **One-click browser extension** — sends the page URL, site cookies and parsing information over the local loopback interface (`127.0.0.1`) to the desktop app.
- **Choose your quality** — pick from the formats available for the video. High resolutions such as 4K / 8K depend on the platform, account and network.
- **Live recording** — record live streams where supported by the platform.
- **More than video** — ordinary file downloads, BT / magnet downloads, and Baidu / Quark / Xunlei Netdisk share pages.
- **Everything included** — required runtimes and tools for downloading and merging media are bundled; no separate Python or FFmpeg installation is needed.
- **Reliable transfers** — resumable downloads, automatic audio/video merging, and SOCKS5 / HTTP / HTTPS proxy support.
- **Login passed automatically** — when a task is sent from the extension, the site cookies are handed to the local desktop app for the download.

## Download

| Source | Link |
|---|---|
| **GitHub Releases** | [Latest release](https://github.com/wen18a-sys/video-downloader/releases/latest) · [All releases](https://github.com/wen18a-sys/video-downloader/releases) |
| Official download page | <https://downvid.cn/download> |
| Website | <https://downvid.cn> |

Current version: **v3.6.11** (2026-12-21) · Windows 10 / 11 (64-bit) · installer about 70 MB

### System requirements

- Windows 10 or Windows 11 (64-bit)
- 1 GHz or faster processor, 512 MB RAM or more
- At least 200 MB of free disk space (space for downloads and temporary files is additional)
- Chrome or Edge for one-click sending; the extension is not required for manual downloads
- A network connection that can reach the target site (a proxy can be used when needed)

### Installation

1. Download the latest `DownVid_Setup_v3.6.11.exe` from [Releases](https://github.com/wen18a-sys/video-downloader/releases) (or from the official download page).
2. Run the installer and follow the wizard. The default installation folder is `C:\Program Files\downvid`.
3. Launch DownVid. **Wait 3–5 seconds on the first launch** — the browser-extension folder is created at that point.
4. Load the extension as described in the [browser extension guide](docs/browser-extension.en.md) (Chrome / Edge).

> The installer is not commercially code-signed, so Windows SmartScreen may show an "Unknown publisher" warning. If the file came from this repository's Releases or the official website, choose "More info → Run anyway".

### Quick start

**Browser extension (recommended)**

1. Open a video page and sign in to the site if needed (for example, YouTube).
2. Click the floating button on the page, or open the extension menu → "Send to downloader".
3. Choose a quality in the desktop app and start the download.

**Paste a link**

1. Launch the app and paste a video link into the input box.
2. After parsing, choose an available quality or format.
3. Choose a destination folder and click "Start download".

See [Quick start](docs/quick-start.en.md) for details.

## Documentation

| Document | Contents |
|---|---|
| [Documentation index](docs/README.en.md) | Entry point for all documents |
| [Quick start](docs/quick-start.en.md) | Installation, first launch, both download methods, uninstall |
| [Browser extension](docs/browser-extension.en.md) | Chrome / Edge loading, updating and troubleshooting |
| [FAQ](docs/faq.en.md) | Sign-in, quality, audio, speed, proxy, updates, licensing |
| Privacy | [中文](docs/PRIVACY_POLICY.txt) · [English](docs/PRIVACY_POLICY_en.txt) |
| [Third-party components](docs/third-party-notices.en.md) | Bundled third-party components, licenses and source links |
| [Changelog](CHANGELOG.en.md) | Main additions and fixes by release |
| [Security policy](SECURITY.en.md) | How to report security issues privately |

## Latest release

### v3.6.11 — 2026-12-21

- Fixed YouTube SABR fallback downloads in the release build; compatible with older runtimes and hot updates now take effect immediately.
- Improved naming around yt-dlp-derived helpers (internal rename only; no runtime dependency).
- Updated the open-source license bundle with Node.js and its bundled npm dependencies (`licenses/node_pot`).

See [CHANGELOG.en.md](CHANGELOG.en.md) and [Releases](https://github.com/wen18a-sys/video-downloader/releases) for details.

## Licensing and support

- **License**: free trial; lifetime licenses are bound to a device. See <https://downvid.cn/buy> for current terms and pricing.
- **Feedback**: use the bug-report or feature-request templates in [Issues](https://github.com/wen18a-sys/video-downloader/issues).
- **Email**: 86564346@qq.com
- **Website**: <https://downvid.cn>

When opening an issue, include the app version, Windows version, target site, steps to reproduce and a redacted log excerpt. **Never post** license keys, machine codes, cookies, order details, phone numbers or other personal information.

## Disclaimer

DownVid is a general-purpose download tool. It does not host, store or provide copyrighted content. Only download content you are allowed to save, and comply with each platform's terms of service and your local laws. You are responsible for how you use the software.

DownVid is not affiliated with YouTube, Bilibili, Douyin, Kuaishou or any other platform; all names and trademarks belong to their respective owners.

## License

Copyright © 2026 清夜无眠. All rights reserved.

- Software license: [English](LICENSE_en.txt) · [简体中文](LICENSE.txt)
- Third-party notices: [docs/third-party-notices.en.md](docs/third-party-notices.en.md)
- Complete third-party license bundle: <https://downvid.cn/static/licenses.zip>

The documentation in this repository describes the software; unless stated otherwise it does not grant any license to the software's source code.
