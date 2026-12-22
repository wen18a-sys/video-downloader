# 快速开始

> 简体中文 | [English](quick-start.md#english)

本页说明如何安装清夜视频下载助手（DownVid），并完成第一次下载。更多问题见 [常见问题](faq.md)。

## 系统要求

- Windows 10 或 Windows 11（64 位）
- 1 GHz 或更高的处理器，512 MB 以上内存
- 至少 200 MB 可用磁盘空间（下载文件、合并时临时文件另计）
- 浏览器扩展需要 Chrome 或 Edge；不使用扩展也可以手动粘贴链接下载

## 下载与安装

### 获取安装包

任选一个官方渠道：

- GitHub Releases：<https://github.com/wen18a-sys/video-downloader/releases>
- 官网下载页：<https://downvid.cn/download>

当前发布版本为 **v3.6.13**，文件名为 `DownVid_Setup_v3.6.13.exe`。Release 说明中会列出安装包大小与 SHA-256。

### 运行安装程序

1. 双击 `DownVid_Setup_v3.6.13.exe`。
2. 按安装向导操作；默认安装目录是 `C:\Program Files\downvid`。
3. 安装完成后，从桌面快捷方式启动程序。

> 安装包未做商业数字签名。Windows SmartScreen 可能显示“未知发布者”或“Windows 已保护你的电脑”。确认文件来自本仓库 Release 或官网后，可以点击“更多信息 → 仍要运行”。不要使用来路不明的第三方修改版。

## 首次启动

1. 启动程序后，等待主界面出现，通常需要约 3–5 秒。
2. **第一次启动会在用户目录生成浏览器扩展文件夹**，之后的启动会直接复用。扩展目录通常位于：

   ```text
   %USERPROFILE%\.video_downloader\extension
   ```

   在资源管理器的地址栏中输入上面的路径即可打开。文件夹里应直接包含 `manifest.json`。
3. 如果状态栏或日志里显示了实际路径，以程序中显示的路径为准。

## 安装浏览器扩展（推荐）

扩展能读取当前页面信息并把任务一键发送给本机程序。完整步骤、截图路径说明与排查见 [浏览器扩展](browser-extension.md)。

简要步骤：

1. 先启动一次程序，确认上面的扩展文件夹已经生成。
2. Chrome 打开 `chrome://extensions`；Edge 打开 `edge://extensions`。
3. 打开“开发者模式”。
4. 点击“加载已解压的扩展程序”（Edge 为“加载解压缩的扩展”），选择 `%USERPROFILE%\.video_downloader\extension` 文件夹。
5. 在浏览器工具栏的扩展菜单中固定本扩展。

> 不要把 ZIP 直接拖进浏览器，也不要选到扩展文件夹的上一级目录。Chrome 和 Edge 需要分别加载。

## 下载视频

### 方法一：用浏览器扩展发送（推荐）

1. 在浏览器中打开视频页面，并登录对应网站账号（例如 YouTube）。
2. 等页面加载完成。页面上的悬浮按钮出现后，点击它；也可以点击工具栏中的扩展图标，再点击“发送到下载器”。
3. 程序收到任务后会解析页面并列出可用格式。
4. 在程序里选择清晰度和保存位置，点击开始下载。

如果页面上没有悬浮按钮，请确认扩展已启用、图标已固定，或直接点扩展图标发送当前页面。

### 方法二：手动粘贴链接

1. 启动程序。
2. 把视频页面链接粘贴到输入框。
3. 点击解析，等待程序列出可用清晰度/格式。
4. 选择需要的清晰度、保存目录，点击“开始下载”。

抖音、快手等平台的手机端分享链接也可以直接粘贴到桌面程序中。

### 其它下载方式

- **普通文件**：支持 EXE、RAR、ZIP、AI 模型等常见文件下载；在支持的页面点击链接即可交给程序处理。
- **磁力 / BT**：在程序中添加磁力链接或种子文件。
- **网盘**：支持百度网盘、夸克网盘、迅雷网盘的分享页面登录下载；可以下载整个分享，或只选目录中的部分文件。

## 基本设置

### 保存位置

在程序里用“浏览”选择保存目录。下载前确认磁盘有足够空间。

### 清晰度

同一个视频通常会有多个清晰度/编码格式可选。解析完成后选择自己需要的一档。可用的最高清晰度取决于平台、账号和网络，有些视频只提供普通清晰度。

### 代理

访问受限网络时，可以启用代理：

1. 勾选“启用代理”。
2. 选择与你的代理软件一致的协议：SOCKS5 / HTTP / HTTPS。
3. 填写代理主机和端口（程序默认端口示例为 21881，可按自己的代理设置修改）。

不需要代理时不要勾选。

### Cookies（登录态）

从浏览器扩展发送任务时，扩展会把当前站点的 Cookies 随任务交给本机桌面程序，用于本次下载。主界面不需要手动配置 Cookies。

如果 YouTube 等站点提示需要登录，先在发送任务的浏览器里登录该站点，再重新发送。

## 更新程序

1. 从 [Releases](https://github.com/wen18a-sys/video-downloader/releases) 下载最新的安装包。
2. 运行安装包，覆盖安装即可。
3. 如提示是否保留配置，按你的需要选择；安装后重新启动程序。

更新浏览器扩展文件后，还需要在 `chrome://extensions` / `edge://extensions` 的扩展卡片里点击“重新加载”，并刷新已打开的视频页面。详见 [浏览器扩展](browser-extension.md)。

## 卸载程序

Windows 11：打开“设置 → 应用 → 已安装的应用”，找到“清夜视频下载助手”，选择“卸载”。
Windows 10：打开“设置 → 应用 → 应用和功能”，找到并卸载。

如只想停用浏览器扩展，可在 `chrome://extensions` 或 `edge://extensions` 中关闭或移除。

## 下一步

- [常见问题](faq.md)
- [浏览器扩展](browser-extension.md)
- [隐私政策](PRIVACY_POLICY.txt)

---

<a id="english"></a>

# Quick start

This page explains how to install DownVid and complete your first download. See the [FAQ](faq.md#english) for more questions.

> English | [Chinese](quick-start.md)

## System requirements

- Windows 10 or Windows 11 (64-bit)
- A 1 GHz or faster processor and at least 512 MB of RAM
- At least 200 MB of free disk space (additional space is needed for downloaded files and temporary files used during merging)
- Chrome or Edge for the browser extension; manual downloads by pasting a link do not require the extension

## Download and install

### Get the installer

Use either official source:

- GitHub Releases: <https://github.com/wen18a-sys/video-downloader/releases>
- Official download page: <https://downvid.cn/download>

The current release is **v3.6.13**, named `DownVid_Setup_v3.6.13.exe`. The Release notes list the installer size and SHA-256.

### Run the installer

1. Double-click `DownVid_Setup_v3.6.13.exe`.
2. Follow the setup wizard. The default installation folder is `C:\Program Files\downvid`.
3. After installation, launch the app from the desktop shortcut.

> The installer is not commercially code-signed. Windows SmartScreen may show "Unknown publisher" or "Windows protected your PC". If the file came from this repository's Releases or the official website, choose "More info → Run anyway". Do not use modified builds from untrusted third-party sites.

## First launch

1. Start the app and wait for the main window, usually 3–5 seconds.
2. **The first launch creates the browser-extension folder in your user profile**; later launches reuse it. It is usually located at:

   ```text
   %USERPROFILE%\.video_downloader\extension
   ```

   Paste that path into File Explorer's address bar to open it. The folder should directly contain `manifest.json`.
3. If the status bar or log shows a different path, use the path shown in the app.

## Install the browser extension (recommended)

The extension reads the current page and sends tasks to the local desktop app with one click. For full steps, path details and troubleshooting, see [Browser extension](browser-extension.md#english).

Quick steps:

1. Start the app once and confirm that the extension folder above exists.
2. Open `chrome://extensions` in Chrome, or `edge://extensions` in Edge.
3. Turn on Developer mode.
4. Click "Load unpacked" and select the `%USERPROFILE%\.video_downloader\extension` folder.
5. Pin the extension from the browser's Extensions menu.

> Do not drag a ZIP into the browser, and do not select the parent of the extension folder. Chrome and Edge must be loaded separately.

## Download a video

### Option 1: Send from the browser extension (recommended)

1. Open the video page in your browser and sign in to the site if needed (for example, YouTube).
2. Wait for the page to load. Click the floating button on the page once it appears, or click the extension icon in the toolbar and then "Send to downloader".
3. The app receives the task, parses the page and lists the available formats.
4. Choose a quality and a destination folder in the app, then start the download.

If no floating button appears, make sure the extension is enabled and pinned, or click the extension icon to send the current page.

### Option 2: Paste a link manually

1. Start the app.
2. Paste the video page link into the input box.
3. Click Parse and wait for the available qualities/formats to appear.
4. Choose the quality and destination folder, then click "Start download".

Mobile share links from sites such as Douyin and Kuaishou can also be pasted directly into the desktop app.

### Other download types

- **Ordinary files**: downloads common files such as EXE, RAR, ZIP and AI models from supported pages.
- **Magnet / BT**: add a magnet link or torrent file in the app.
- **Netdisk**: supports Baidu Netdisk, Quark Netdisk and Xunlei Netdisk share pages after signing in. Download the whole share, or select only some files/folders.

## Basic settings

### Destination folder

Use Browse in the app to choose a destination folder. Make sure there is enough free disk space before downloading.

### Quality

A video usually offers several qualities and codecs. Pick the one you need after parsing. The highest available quality depends on the platform, account and network; some videos only offer standard quality.

### Proxy

If you need a proxy to reach the site:

1. Enable the proxy option.
2. Choose the protocol that matches your proxy software: SOCKS5 / HTTP / HTTPS.
3. Enter the proxy host and port. The app's default port example is 21881; change it to match your proxy.

Leave the proxy option off if you do not need one.

### Cookies (sign-in state)

When a task is sent from the browser extension, the extension hands the current site's cookies to the local desktop app for that download. There is no need to configure cookies manually in the main window.

If YouTube or another site asks you to sign in, sign in to that site in the browser that sends the task, then send the page again.

## Updating

1. Download the latest installer from [Releases](https://github.com/wen18a-sys/video-downloader/releases).
2. Run the installer and install over the existing version.
3. If asked whether to keep your settings, choose as needed, then restart the app.

After the extension files are updated, also click the Reload button on the extension card in `chrome://extensions` / `edge://extensions` and refresh any open video pages. See [Browser extension](browser-extension.md#english).

## Uninstall

Windows 11: open Settings → Apps → Installed apps, find DownVid and select Uninstall.
Windows 10: open Settings → Apps → Apps & features, find and uninstall it.

To only disable the browser side, turn off or remove the extension at `chrome://extensions` or `edge://extensions`.

## Next

- [FAQ](faq.md#english)
- [Browser extension](browser-extension.md#english)
- [Privacy policy](PRIVACY_POLICY_en.txt)

