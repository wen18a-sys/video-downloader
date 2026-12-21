# 安全策略

> 简体中文 | [English](SECURITY.md#english)

## 支持的版本

我们只为**最新发布版本**提供安全修复。请使用 [Releases](https://github.com/wen18a-sys/video-downloader/releases/latest) 中的最新安装包。

## 报告安全问题

如果你发现了可能影响用户的安全问题（例如安装包完整性、更新机制、权限边界、扩展与本机程序的通信等），请**不要先公开提交 Issue**。

请发送邮件到 **86564346@qq.com**，标题注明 `[DownVid Security]`，并尽量包含：

- 受影响的版本与组件（桌面程序 / 浏览器扩展 / 更新机制）
- 问题描述与可能的影响
- 复现步骤或概念验证（PoC）
- 你希望如何署名（可选）

我们会尽快确认收到，并在核实后评估修复。在修复发布前，请不要公开漏洞细节或可被直接利用的 PoC。

## 不在范围内

- 第三方网站、视频平台本身的行为或其服务条款
- 需要物理接触已解锁设备才能实施的问题
- 用户自行修改安装包、使用第三方修改版或从非官方渠道下载产生的问题
- 仅影响已停止支持版本的问题

## 安全使用建议

- 只从本仓库 Releases 或官网 <https://downvid.cn> 下载安装包。
- 核对 Release 说明中的安装包大小与 SHA-256。
- 不要在 Issue 或其它公开渠道粘贴授权码、机器码、Cookie、订单信息或其它个人敏感信息。
- 浏览器扩展只应加载自官方生成的 `extension` 文件夹；不要使用第三方修改的扩展。

---

<a id="english"></a>

# Security Policy

> English | [Chinese](SECURITY.md)

## Supported versions

Security fixes are provided only for the **latest release**. Please use the installer from [Releases](https://github.com/wen18a-sys/video-downloader/releases/latest).

## Reporting a security issue

If you find a security problem that could affect users (for example installer integrity, the update mechanism, permission boundaries, or communication between the extension and the local app), please **do not open a public issue first**.

Email **86564346@qq.com** with `[DownVid Security]` in the subject. Include as much of the following as possible:

- Affected version and component (desktop app / browser extension / update mechanism)
- Description of the problem and its possible impact
- Reproduction steps or a proof of concept (PoC)
- How you would like to be credited (optional)

We will acknowledge receipt as soon as possible and evaluate a fix after verification. Please do not publish details or directly exploitable PoCs before a fix is released.

## Out of scope

- The behavior or terms of service of third-party sites and video platforms
- Issues that require physical access to an unlocked device
- Problems caused by users modifying the installer, using third-party modified builds, or downloading from unofficial channels
- Issues that only affect versions that are no longer supported

## Safety tips

- Download installers only from this repository's Releases or the official website <https://downvid.cn>.
- Compare the installer size and SHA-256 with the Release notes.
- Never post license keys, machine codes, cookies, order information or other personal data in Issues or other public channels.
- Only load the official generated `extension` folder; do not use modified third-party extensions.

