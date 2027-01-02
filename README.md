<div align="center">

<img src="docs/assets/icon.png" width="96" height="96" alt="清夜视频下载助手图标">

# 清夜视频下载助手 · DownVid

**把网页视频和字幕（如有）下载到电脑。简单、稳定的 Windows 视频下载工具。**

[![Latest release](https://img.shields.io/github/v/release/wen18a-sys/video-downloader?style=flat-square&label=release)](https://github.com/wen18a-sys/video-downloader/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-2563eb?style=flat-square&logo=windows&logoColor=white)](#系统要求)
[![Website](https://img.shields.io/badge/website-downvid.cn-16a34a?style=flat-square&logo=googlechrome&logoColor=white)](https://downvid.cn)
[![License](https://img.shields.io/badge/license-Custom%20shared%20software-6b7280?style=flat-square)](LICENSE.txt)

[简体中文](README.md) | [English](README.md#english) · [官网](https://downvid.cn) · [下载页](https://downvid.cn/download) · [更新日志](CHANGELOG.md) · [文档中心](docs/README.md)

</div>

清夜视频下载助手（DownVid）是一款运行在 Windows 上的视频下载工具。你可以通过浏览器扩展把正在浏览的页面一键发送到桌面程序，也可以直接粘贴视频链接；解析后选择清晰度，下载并自动合并为可播放文件。

除了网页视频和直播，它还支持 m3u8 / mp4 / flv 等媒体格式、EXE / RAR / ZIP / AI 模型等常见文件、BT / 磁力链接，以及百度网盘、夸克网盘、迅雷网盘的分享页面下载。

> 本仓库是官方的**安装包发布、使用文档与版本记录**仓库。软件本体为闭源共享软件，**不是开源项目**；可免费试用，完整使用需购买授权。

<a id="english"></a>

DownVid is a Windows video downloader. Use the browser extension to send the page you are viewing to the desktop app with one click, or simply paste a link. Pick a quality, then let DownVid download and merge the file for you.

Besides web videos and live streams, it also supports common files such as EXE / RAR / ZIP / AI models, BT / magnet links, and Baidu Netdisk, Quark Netdisk and Xunlei Netdisk share pages.

> This repository is the official home for **Windows builds, documentation and release notes**. The application itself is closed-source shared software and is **not an open-source project**. It can be tried for free; a license is required for continued use.

## 功能亮点

- **100+ 平台**：支持 YouTube、哔哩哔哩、抖音、快手、优酷等 100+ 视频与影视平台。抖音 / 快手的手机端分享链接也可粘贴到桌面软件下载。
- **浏览器扩展一键发送**：读取当前页面地址、当前站点 Cookies 和页面解析所需信息，经本机 `127.0.0.1` 交给桌面程序，无需手动复制粘贴。
- **清晰度自选**：解析完成后从可用格式里选择清晰度；高画质（如 4K / 8K）取决于平台、账号权限与网络环境。
- **直播录制**：支持直播内容录制（是否可用取决于平台与直播源）。
- **不止视频**：普通文件下载、BT / 磁力下载、百度网盘 / 夸克网盘 / 迅雷网盘分享页登录下载。
- **内置运行环境**：安装包自带下载与音视频合并所需的运行库和工具，无需另装 Python 或 FFmpeg。
- **稳定下载**：断点续传、自动合并音视频，并支持 SOCKS5 / HTTP / HTTPS 代理。
- **登录态自动传递**：从扩展发送任务时自动携带当前站点 Cookies，登录后才能访问的内容可直接解析下载。

## Highlights

- **100+ sites** — YouTube, Bilibili, Douyin, Kuaishou, Youku and more. Mobile share links from Douyin / Kuaishou can also be pasted into the desktop app.
- **One-click browser extension** — sends the page URL, site cookies and parsing information over the local loopback interface (`127.0.0.1`) to the desktop app.
- **Choose your quality** — pick from the formats available for the video. High resolutions such as 4K / 8K depend on the platform, account and network.
- **Live recording** — record live streams where supported by the platform.
- **More than video** — ordinary file downloads, BT / magnet downloads, and Baidu / Quark / Xunlei Netdisk share pages.
- **Everything included** — required runtimes and tools for downloading and merging media are bundled; no separate Python or FFmpeg installation is needed.
- **Reliable transfers** — resumable downloads, automatic audio/video merging, and SOCKS5 / HTTP / HTTPS proxy support.
- **Login passed automatically** — when a task is sent from the extension, the site cookies are handed to the local desktop app for the download.

## 下载

| 渠道 | 链接 |
|---|---|
| **直接下载 v3.7.5 安装包** | [DownVid_Setup_v3.7.5.exe](https://github.com/wen18a-sys/video-downloader/releases/download/v3.7.5/DownVid_Setup_v3.7.5.exe) |
| **GitHub Releases** | [最新版本](https://github.com/wen18a-sys/video-downloader/releases/latest) · [全部 Release](https://github.com/wen18a-sys/video-downloader/releases) |
| 官网下载页 | <https://downvid.cn/download> |
| 官网首页 | <https://downvid.cn> |

当前版本：**v3.7.5**（2027-01-02）· Windows 10 / 11（64 位）· 安装包约 72 MB

## Download

| Source | Link |
|---|---|
| **Download v3.7.5 installer** | [DownVid_Setup_v3.7.5.exe](https://github.com/wen18a-sys/video-downloader/releases/download/v3.7.5/DownVid_Setup_v3.7.5.exe) |
| **GitHub Releases** | [Latest release](https://github.com/wen18a-sys/video-downloader/releases/latest) · [All releases](https://github.com/wen18a-sys/video-downloader/releases) |
| Official download page | <https://downvid.cn/download> |
| Website | <https://downvid.cn> |

Current version: **v3.7.5** (2027-01-02) · Windows 10 / 11 (64-bit) · installer about 72 MB

### 系统要求

- Windows 10 或 Windows 11（64 位）
- 1 GHz 或更高的处理器、512 MB 以上内存
- 至少 200 MB 可用磁盘空间（下载文件及临时空间另计）
- 一键发送功能需要 Chrome 或 Edge；普通下载不需要扩展
- 能正常访问目标网站的网络环境（受限网络可使用代理）

### System requirements

- Windows 10 or Windows 11 (64-bit)
- 1 GHz or faster processor, 512 MB RAM or more
- At least 200 MB of free disk space (space for downloads and temporary files is additional)
- Chrome or Edge for one-click sending; the extension is not required for manual downloads
- A network connection that can reach the target site (a proxy can be used when needed)

### 安装

1. 从 [Releases](https://github.com/wen18a-sys/video-downloader/releases) 下载最新的 `DownVid_Setup_v3.7.5.exe`（或从官网下载页获取）。
2. 双击运行安装包，按安装向导完成安装；默认安装目录为 `C:\Program Files\downvid`。
3. 安装后启动程序。**首次启动需等待约 3–5 秒**，此时才会生成浏览器扩展目录。
4. 按 [浏览器扩展安装指南](docs/browser-extension.md) 加载扩展（Chrome / Edge）。

> 安装包未做商业数字签名，Windows SmartScreen 可能提示“未知发布者”。只要文件来自本仓库 Release 或官网，可选择“更多信息 → 仍要运行”。

### Installation

1. Download the latest `DownVid_Setup_v3.7.5.exe` from [Releases](https://github.com/wen18a-sys/video-downloader/releases) (or from the official download page).
2. Run the installer and follow the wizard. The default installation folder is `C:\Program Files\downvid`.
3. Launch DownVid. **Wait 3–5 seconds on the first launch** — the browser-extension folder is created at that point.
4. Load the extension as described in the [browser extension guide](docs/browser-extension.md#english) (Chrome / Edge).

> The installer is not commercially code-signed, so Windows SmartScreen may show an "Unknown publisher" warning. If the file came from this repository's Releases or the official website, choose "More info → Run anyway".

### 快速使用

**方式一：浏览器扩展（推荐）**

1. 打开视频页面并登录网站账号（如 YouTube）。
2. 点击页面上的悬浮按钮，或点击扩展图标 →「发送到下载器」。
3. 在桌面程序里选择清晰度，点击下载。

**方式二：粘贴链接**

1. 启动程序，将视频链接粘贴到输入框。
2. 解析后选择合适的清晰度或格式。
3. 选择保存目录，点击「开始下载」。

更详细的步骤见 [快速开始](docs/quick-start.md)。

### Quick start

**Browser extension (recommended)**

1. Open a video page and sign in to the site if needed (for example, YouTube).
2. Click the floating button on the page, or open the extension menu → "Send to downloader".
3. Choose a quality in the desktop app and start the download.

**Paste a link**

1. Launch the app and paste a video link into the input box.
2. After parsing, choose an available quality or format.
3. Choose a destination folder and click "Start download".

See [Quick start](docs/quick-start.md#english) for details.

## 文档

| 文档 | 内容 |
|---|---|
| [文档中心](docs/README.md) | 所有文档的入口 |
| [快速开始](docs/quick-start.md) | 安装、首次启动、两种下载方式、卸载 |
| [浏览器扩展](docs/browser-extension.md) | Chrome / Edge 加载、更新与排查 |
| [常见问题](docs/faq.md) | 登录、画质、声音、速度、代理、更新、授权等 |
| [隐私与数据](docs/PRIVACY_POLICY.txt) | 隐私政策（中文，另有 [English](docs/PRIVACY_POLICY_en.txt)） |
| [第三方组件与许可](docs/third-party-notices.md) | 随包第三方组件、许可证与源码入口 |
| [更新日志](CHANGELOG.md) | 各版本的主要新增与修复 |
| [安全策略](SECURITY.md) | 安全问题如何私下报告 |

## Documentation

| Document | Contents |
|---|---|
| [Documentation index](docs/README.md#english) | Entry point for all documents |
| [Quick start](docs/quick-start.md#english) | Installation, first launch, both download methods, uninstall |
| [Browser extension](docs/browser-extension.md#english) | Chrome / Edge loading, updating and troubleshooting |
| [FAQ](docs/faq.md#english) | Sign-in, quality, audio, speed, proxy, updates, licensing |
| Privacy | [Chinese](docs/PRIVACY_POLICY.txt) · [English](docs/PRIVACY_POLICY_en.txt) |
| [Third-party components](docs/third-party-notices.md#english) | Bundled third-party components, licenses and source links |
| [Changelog](CHANGELOG.md#english) | Main additions and fixes by release |
| [Security policy](SECURITY.md#english) | How to report security issues privately |

## 最新更新

### v3.7.5 — 2027-01-02

- 优化组件更新检查，组件已是最新时不再重复下载。

### v3.7.4 — 2027-01-01

- 修复部分环境下站点插件加载异常的问题。
- 优化组件热更流程，避免热更后插件丢失。
- 修复部分网络环境下 BT 端口分配异常。

### v3.7.1 — 2026-12-29

- 优化界面显示与后台通信的稳定性。
- 新增联动 API 接口，支持下载完成后自动填入视频编辑软件。
- 优化部分组件的更新与加载流程。

### v3.6.16 — 2026-12-24

- 修复 YouTube 视频解析与下载失败的问题。
- 优化 YouTube 连续下载的启动速度。
- 优化日志显示，减少无关信息。

### v3.6.15 — 2026-12-23

- 修复 YouTube 视频下载失败的问题。
- 优化部分站点解析稳定性。
- 提升整体使用体验。

### v3.6.14 — 2026-12-23

- 修复 YouTube 视频下载失败的问题。
- 优化部分站点解析稳定性。
- 提升整体使用体验。

完整说明见 [CHANGELOG.md](CHANGELOG.md) 与 [Releases](https://github.com/wen18a-sys/video-downloader/releases)。

## Latest release

### v3.7.5 — 2027-01-02

- Improved component update checks so components are no longer downloaded again when already up to date.

### v3.7.4 — 2027-01-01

- Fixed site plugin loading issues in some environments.
- Improved the component hot-update flow to prevent plugins from being removed after updates.
- Fixed BT port allocation issues in some network environments.

### v3.7.1 — 2026-12-29

- Improved the stability of UI display and background communication.
- Added an integration API for automatically importing completed downloads into video editing software.
- Improved the update and loading process for some components.

### v3.6.16 — 2026-12-24

- Fixed YouTube video parsing and download failures.
- Improved startup speed for consecutive YouTube downloads.
- Improved log display by removing irrelevant details.

### v3.6.15 — 2026-12-23

- Fixed YouTube video downloads failing.
- Improved parsing stability on some sites.
- General experience improvements.

### v3.6.14 — 2026-12-23

- Fixed YouTube video downloads failing.
- Improved parsing stability on some sites.
- General experience improvements.

See [CHANGELOG.md#english](CHANGELOG.md#english) and [Releases](https://github.com/wen18a-sys/video-downloader/releases) for details.

## 授权与技术支持

- **软件授权**：免费试用；永久授权为设备绑定，价格与条款以官网购买页 <https://downvid.cn/buy> 为准。
- **问题反馈**：使用 [Issues](https://github.com/wen18a-sys/video-downloader/issues) 的 bug 模板或功能建议模板。
- **联系邮箱**：86564346@qq.com
- **官网**：<https://downvid.cn>

提交 Issue 时请附上：程序版本、Windows 版本、目标站点、操作步骤和（脱敏后的）日志片段。**请勿上传**授权码、机器码、Cookie、订单信息、手机号或其他个人敏感信息。

## Licensing and support

- **License**: free trial; lifetime licenses are bound to a device. See <https://downvid.cn/buy> for current terms and pricing.
- **Feedback**: use the bug-report or feature-request templates in [Issues](https://github.com/wen18a-sys/video-downloader/issues).
- **Email**: 86564346@qq.com
- **Website**: <https://downvid.cn>

When opening an issue, include the app version, Windows version, target site, steps to reproduce and a redacted log excerpt. **Never post** license keys, machine codes, cookies, order details, phone numbers or other personal information.

## 免责声明

本软件是通用下载工具，不托管、不存储、不主动提供任何受版权保护的内容。请仅下载你有权保存的内容，并遵守目标平台的服务条款和所在地法律法规；因使用本软件产生的版权或其他法律责任由使用者自行承担。

本软件与 YouTube、哔哩哔哩、抖音、快手等平台没有隶属或合作关系；相关名称与商标归各自权利人所有。

## Disclaimer

DownVid is a general-purpose download tool. It does not host, store or provide copyrighted content. Only download content you are allowed to save, and comply with each platform's terms of service and your local laws. You are responsible for how you use the software.

DownVid is not affiliated with YouTube, Bilibili, Douyin, Kuaishou or any other platform; all names and trademarks belong to their respective owners.

## 许可证

Copyright © 2026 清夜无眠。保留所有权利。

- 软件许可协议（中文）：[LICENSE.txt](LICENSE.txt) · [English](LICENSE_en.txt)
- 第三方组件声明：[docs/third-party-notices.md](docs/third-party-notices.md)
- 完整第三方许可证包：<https://downvid.cn/static/licenses.zip>

本仓库中的文档用于介绍和说明本软件；除非另有说明，文档内容不得视为对软件源代码的授权。

## License

Copyright © 2026 Qingye Wumian. All rights reserved.

- Software license: [English](LICENSE_en.txt) · [Chinese](LICENSE.txt)
- Third-party notices: [docs/third-party-notices.md#english](docs/third-party-notices.md#english)
- Complete third-party license bundle: <https://downvid.cn/static/licenses.zip>

The documentation in this repository describes the software; unless stated otherwise it does not grant any license to the software's source code.
