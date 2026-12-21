# 更新日志

> 简体中文 | [English](CHANGELOG.md#english)

本文件记录 GitHub 发布版本的用户可见变更；每个版本的安装包见 [Releases](https://github.com/wen18a-sys/video-downloader/releases)。

## v3.6.12 — 2026-12-22

**清晰度与选档**

- 修复抖音 4K 档位漏认：档位按实际分辨率排序，设置“最高档”可正确选中 4K。
- 快手、TikTok、芒果TV 等站点插件的清晰度识别改进：优先使用档位自带分辨率，兼容 2K / 4K / 8K 标签，竖屏按短边计算。
- 公共分辨率解析支持 `2K/4K/8K`、`1080p60`、`3840x2160`、`1920, 1080` 等写法，并避免把无关数字误认成清晰度。
- 兼容旧运行时，热更插件在旧版共享解析上仍能识别常见清晰度标签。

**其他**

- 用户手册更新为 v3.6.12。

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

## v3.2.1 — 2026-08-12

- 修复文件命名逻辑（标题优先，避免使用 CDN 数字文件名）。
- 恢复新片场播放器清单的最高画质下载。
- 更新检查改为版本号比较，不再提示降级。
- 文档排版调整。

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

## v3.6.12 — 2026-12-22

**Quality and selection**

- Fixed missing 4K tiers on Douyin: tiers now sort by actual resolution, so "highest quality" selects 4K correctly.
- Improved quality detection for Kuaishou, TikTok, Mango TV and other site plugins: prefer the tier's own resolution, recognize 2K / 4K / 8K labels, and use the short side for vertical videos.
- The shared resolution parser now supports forms such as `2K/4K/8K`, `1080p60`, `3840x2160` and `1920, 1080`, without mistaking unrelated numbers for quality.
- Compatibility with older runtimes: hot-updated plugins still recognize common quality labels on the previous shared parser.

**Other**

- Updated the user manual to v3.6.12.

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

