# 更新日志

> 简体中文 | [English](CHANGELOG.md#english)

本文件记录 GitHub 发布版本的用户可见变更；每个版本的安装包见 [Releases](https://github.com/wen18a-sys/video-downloader/releases)。

## v3.7.3 — 2027-01-01

- 远端站点插件新增本机授权绑定：首次启动联网校验授权与服务器时间，运行密钥自动签发与续期。
- 6 个核心插件文件随安装包提供，启动更快。
- 试用期内支持应用内升级及标准插件、浏览器扩展、配方热更；网盘等付费扩展仍仅限付费授权。
- 修复部分网络环境下 BT 监听端口分配异常。

## v3.7.2 — 2026-12-31

- 修复保存位置设置未生效的问题，下载文件会按设置目录保存。
- 优化 Hugging Face 国内镜像与 GitHub 源码归档的下载流程。
- 更新浏览器扩展与随包用户手册。

## v3.7.1 — 2026-12-29

- 优化界面显示与后台通信的稳定性。
- 新增联动 API 接口，支持下载完成后自动填入视频编辑软件。
- 优化部分组件的更新与加载流程。

## v3.6.16 — 2026-12-24

- 修复 YouTube 视频解析与下载失败的问题。
- 优化 YouTube 连续下载的启动速度。
- 优化日志显示，减少无关信息。

## v3.6.15 — 2026-12-23

- 修复 YouTube 视频下载失败的问题。
- 优化部分站点解析稳定性。
- 提升整体使用体验。

## v3.6.14 — 2026-12-23

- 修复 YouTube 视频下载失败的问题。
- 优化部分站点解析稳定性。
- 提升整体使用体验。

## v3.6.13 — 2026-12-22

- 优化提示信息显示，日常使用更清爽。
- 优化直播出错时的提示文案。
- 提升整体使用体验。

## v3.6.12 — 2026-12-22

- 修复抖音部分视频无法选择最高清晰度的问题。
- 优化快手等平台的清晰度选择体验。
- 更新用户使用手册。

## v3.6.11 — 2026-12-21

**修复**

- 修复正式版（剥离远端插件）中 YouTube SABR 备用下载因插件依赖而失败的问题。
- 兼容没有新共享运行时的旧版客户端：旧运行时也能加载新版 YouTube 插件并正常选档。
- 修复热更新后旧运行时仍引用首次加载的旧解析函数的问题；重新加载后即时生效。
- 更新开源许可与组件清单：加入 Node.js 22.23.4 运行时及随包 npm 依赖（`licenses/node_pot`）。

**其他**

- 内部 codec / 排序辅助函数改为中性命名，不再带 `ytdlp` 前缀（仅重命名，不引入任何运行时依赖）。
- 用户手册更新为 v3.6.11。

## v3.6.10 — 2026-12-21

**YouTube**

- 登录点播优先使用 TV 客户端：支持 4K / 8K 直链，MP4 优先，清晰度与格式排序对齐 yt-dlp。
- 修复字幕解析：缺少 PO Token 的 `exp=xpe` 字幕改用 TV 响应的字幕。
- 选档过滤未识别的 IAMF 音轨（itag 773），默认保留 AAC 140。

**扩展与日志**

- 浏览器扩展移除 PO Token 预热与等待，发送页面更轻快；桌面端只在需要时生成令牌。
- 下载日志统一带时间戳，排查问题更清楚。

## v3.6.9 — 2026-12-19

- 改进 YouTube SABR / UMP 流式下载，支持高清（含 4K / 8K）下载。
- 随包携带 Node.js 运行时，用于在 SABR 会话中生成 poToken。

## v3.2.0 — 2026-08-11

- 新增客户端自动更新检查。
- 修复下载 `.exe` 文件被误命名为 `.mp4` 的问题。

## v3.1.0 — 2026-08-06

- 早期版本：支持 YouTube、Bilibili、优酷、抖音等平台；支持 4K / 8K 高清视频下载；浏览器扩展一键发送链接；服务器授权验证。

---

更早的版本信息（如有）请查看 [全部 Release](https://github.com/wen18a-sys/video-downloader/releases)。

---

<a id="english"></a>

# Changelog

This file records user-visible changes in GitHub releases. Installers for each version are available on [Releases](https://github.com/wen18a-sys/video-downloader/releases).

> English | [Chinese](CHANGELOG.md)

## v3.7.3 — 2027-01-01

- Remote site plugins are now bound to the licensed machine: authorization and server time are checked at startup, and the runtime key is issued and renewed automatically.
- Six core plugin files are bundled with the installer for faster startup.
- Trial users can now update the app in place and receive updates for standard plugins, the browser extension and site recipes; paid-only extended features remain restricted to paid licenses.
- Fixed BT listening port allocation failures on some networks.

## v3.7.2 — 2026-12-31

- Fixed the issue where the configured download location could be ignored; downloads now save to the selected folder.
- Improved download handling for the Hugging Face mirror and GitHub source archives.
- Updated the browser extension and bundled user manuals.

## v3.7.1 — 2026-12-29

- Improved the stability of UI display and background communication.
- Added an integration API for automatically importing completed downloads into video editing software.
- Improved the update and loading process for some components.

## v3.6.16 — 2026-12-24

- Fixed YouTube video parsing and download failures.
- Improved startup speed for consecutive YouTube downloads.
- Improved log display by removing irrelevant details.

## v3.6.15 — 2026-12-23

- Fixed YouTube video downloads failing.
- Improved parsing stability on some sites.
- General experience improvements.

## v3.6.14 — 2026-12-23

- Fixed YouTube video downloads failing.
- Improved parsing stability on some sites.
- General experience improvements.

## v3.6.13 — 2026-12-22

- Improved how on-screen messages appear for a cleaner everyday experience.
- Improved the error messages shown for live-stream issues.
- General experience improvements.

## v3.6.12 — 2026-12-22

- Fixed an issue where some Douyin videos could not select the highest available quality.
- Improved the quality selection experience on Kuaishou and other platforms.
- Updated the user manual.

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

## v3.2.0 — 2026-08-11

- Added automatic update checks in the client.
- Fixed `.exe` downloads being misnamed as `.mp4`.

## v3.1.0 — 2026-08-06

- Early release: support for YouTube, Bilibili, Youku, Douyin and other platforms; 4K / 8K HD video downloads; one-click sending from the browser extension; server-side license verification.

---

For older release information (if any), see [All releases](https://github.com/wen18a-sys/video-downloader/releases).
