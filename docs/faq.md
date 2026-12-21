# 常见问题

> 简体中文 | [English](faq.md#english)

## 安装与运行

### Windows 提示“未知发布者”或 SmartScreen 拦截

安装包没有购买商业代码签名证书，Windows 可能把它标为“未知发布者”。请确认文件来自本仓库的 Releases 或官网 <https://downvid.cn/download>；确认无误后可以点击“更多信息 → 仍要运行”。

不要在第三方下载站下载重新打包的安装包。

### 支持哪些 Windows 版本？

Windows 10 / Windows 11（64 位）。更旧的系统没有经过测试，不保证可用。

### 支持 Mac、Linux 或手机吗？

不支持。清夜视频下载助手是 Windows 桌面程序。抖音、快手等手机端复制出来的分享链接可以发送到 Windows 程序下载。

### 如何更新到新版本？

从 [Releases](https://github.com/wen18a-sys/video-downloader/releases) 或官网下载最新安装包，运行后覆盖安装即可。更新浏览器扩展后还要在扩展管理页点击“重新加载”，见 [浏览器扩展](browser-extension.md)。

### 卸载后，已下载的文件会被删除吗？

下载到你指定目录的文件不会被卸载程序删除。程序自己的配置和下载记录可能随卸载被清除，卸载时请留意向导提示。

## 下载与网站支持

### 支持哪些网站？

支持 YouTube、哔哩哔哩、抖音、快手、优酷等 100+ 视频与影视平台，也支持直播、m3u8 / mp4 / flv 等媒体格式和常见普通文件。完整说明见 [官网](https://downvid.cn)。实际可用性会随平台规则变化，请使用最新版本。

### 为什么解析不到视频或清晰度很少？

请先确认：

1. 使用的是最新版本。
2. 目标页面是公开可访问的视频页面；需要登录的视频，先在发送任务的浏览器里登录。
3. 网络环境可以访问该站点。
4. 页面链接是视频页面，而不是站点首页或其它不支持的类型。

如果问题持续出现，请用 [问题反馈](https://github.com/wen18a-sys/video-downloader/issues/new/choose) 提交，并附上站点和脱敏日志。

### 下载的视频没有声音？

程序会自动下载并合并音视频，不需要另装合并工具。如果文件没有声音，请先确认使用的是最新版；如果仍可复现，携带视频链接、所选清晰度和日志反馈。

### 下载速度很慢？

可以尝试：

- 切换或关闭代理，检查网络连接；
- 不要同时进行过多任务；
- 稍后再试（部分平台会限速）；
- 如果只有某个站点慢，请把它和其它站点对比后一起反馈。

### YouTube 提示 “Sign in to confirm you're not a bot” 或要求登录

先在发送任务的那个浏览器里登录 YouTube，再通过浏览器扩展重新发送该页面。扩展会把当前站点的 Cookies 交给本机程序用于本次下载。主界面没有单独的 Cookies 开关。

### 浏览器扩展无法连接程序

确认：

1. 桌面程序正在运行；
2. 扩展已经启用，并且加载的是正确的 `extension` 文件夹；
3. 重新加载扩展、刷新页面后再发送；
4. 防火墙没有阻止本机程序。

更多排查见 [浏览器扩展](browser-extension.md)。

### 代理怎么设置？

在程序的设置中勾选“启用代理”，协议选择与代理软件一致的 SOCKS5 / HTTP / HTTPS，再填写主机和端口。不需要代理时不要勾选。

### 支持磁力和网盘吗？

支持 BT / 磁力链接和种子文件（依赖随包组件）；支持百度网盘、夸克网盘、迅雷网盘的分享页面登录下载，可下载整个分享或按目录选择部分文件。网盘功能可能需要登录对应账号。

### 为什么某些高画质（4K / 8K）没有？

可用的最高清晰度取决于平台、视频本身、账号权限和当前登录状态。程序会显示解析后真正可用的格式；没有的清晰度不会显示。

## 授权、隐私与开源

### 软件是开源的么？在哪里看源代码？

软件本体是闭源共享软件，源代码不公开发布。随包使用的第三方开源组件、它们的许可证以及部分组件的源码获取方式，见 [第三方组件与许可](third-party-notices.md) 和 [licenses 仓库](https://github.com/wen18a-sys/licenses)。

### 如何试用和购买？

可以从官网下载最新版试用。永久授权、价格和条款以官网购买页 <https://downvid.cn/buy> 为准。

### 更换电脑怎么办？

按当前许可条款，授权会绑定设备；更换设备通常需要重新购买。具体以许可证和官网说明为准。

### 软件会把我的下载内容上传到服务器吗？

不会。下载的页面、Cookies 和下载地址仅在本机用于解析和下载。授权验证、匿名错误诊断数据的处理方式，详见 [隐私政策](PRIVACY_POLICY.txt)。

### 在 GitHub Issue 里可以贴日志吗？

可以，但请先**脱敏**：不要上传授权码、机器码、Cookie、完整页面地址中的个人参数、订单号、手机号或其它个人敏感信息。只保留时间、阶段、错误码等排查所需信息。

## 还可以去哪里反馈？

- [GitHub Issues](https://github.com/wen18a-sys/video-downloader/issues)（使用模板）
- 邮箱：86564346@qq.com
- 官网：<https://downvid.cn>

---

<a id="english"></a>

# FAQ

> English | [Chinese](faq.md)

## Installation and running

### Windows says "Unknown publisher" or SmartScreen blocks the installer

The installer has no commercial code-signing certificate, so Windows may show "Unknown publisher". Confirm the file came from this repository's Releases or the official site <https://downvid.cn/download>; after that you can choose "More info → Run anyway".

Do not download repackaged installers from third-party download sites.

### Which Windows versions are supported?

Windows 10 / Windows 11 (64-bit). Older systems have not been tested and are not guaranteed to work.

### Are macOS, Linux or mobile supported?

No. DownVid is a Windows desktop application. Mobile share links copied from Douyin, Kuaishou and similar apps can be sent to the Windows app for download.

### How do I update?

Download the latest installer from [Releases](https://github.com/wen18a-sys/video-downloader/releases) or the official site and install it over the existing version. After updating browser-extension files, click Reload on the extension management page — see [Browser extension](browser-extension.md#english).

### Will my downloaded files be deleted if I uninstall the app?

Files you saved to your chosen destination are not deleted by the uninstaller. The app's own settings and download history may be removed during uninstall; check the uninstaller's prompts.

## Downloads and site support

### Which sites are supported?

DownVid supports YouTube, Bilibili, Douyin, Kuaishou, Youku and 100+ other video and entertainment sites, along with live streams, m3u8 / mp4 / flv media and common files. See the [official website](https://downvid.cn). Actual availability changes with platform rules; use the latest version.

### Why is parsing failing or showing very few qualities?

Check the following first:

1. You are using the latest version.
2. The page is a publicly accessible video page. For videos that require sign-in, sign in to the site in the browser that sends the task.
3. Your network can reach the site.
4. The link is a video page rather than a site homepage or another unsupported content type.

If the problem persists, submit a [bug report](https://github.com/wen18a-sys/video-downloader/issues/new/choose) with the site and a redacted log.

### The downloaded video has no sound

The app downloads and merges audio and video automatically; you do not need to install any merging tool. If the output has no sound, first make sure you are on the latest version. If it still happens, report it with the video link, the quality you chose and the log.

### Downloads are very slow

You can try:

- Switching to another proxy or turning the proxy off, and checking your network;
- Running fewer tasks at once;
- Trying again later (some platforms throttle downloads);
- If only one site is slow, note how other sites behave when reporting it.

### YouTube says "Sign in to confirm you're not a bot" or asks me to sign in

Sign in to YouTube in the browser you use to send the task, then send the page again from the browser extension. The extension passes the current site's cookies to the local app for that download. There is no separate cookies setting in the main window.

### The browser extension cannot connect to the app

Make sure:

1. The desktop app is running;
2. The extension is enabled and loaded from the correct `extension` folder;
3. You have reloaded the extension and refreshed the page before sending again;
4. A firewall is not blocking the local app.

See [Browser extension](browser-extension.md#english) for more.

### How do I configure a proxy?

Open the app's settings, enable the proxy option, choose the SOCKS5 / HTTP / HTTPS protocol that matches your proxy software, then enter the host and port. Leave it off if you do not need a proxy.

### Are magnets and netdisks supported?

BT / magnet links and torrent files are supported (through bundled components). Baidu Netdisk, Quark Netdisk and Xunlei Netdisk share pages are supported after signing in to the netdisk account; download the whole share or select only some files in a folder.

### Why is a high quality such as 4K / 8K not available?

The highest available quality depends on the platform, the video itself, the account permissions and the current sign-in state. The app shows the formats that are actually available after parsing; qualities that are not offered are not shown.

## Licensing, privacy and open source

### Is the software open source? Where is the source code?

The application itself is closed-source shared software; its source code is not published. The bundled third-party open-source components, their licenses and source links are listed under [Third-party components](third-party-notices.md#english) and in the [licenses repository](https://github.com/wen18a-sys/licenses).

### How do I try or buy it?

Download the latest version from the official website for a trial. For lifetime licensing, pricing and terms, see the official purchase page <https://downvid.cn/buy>.

### What if I change computers?

Under the current license terms, a license is bound to a device; moving to another device normally requires a new purchase. See the license and the official website for the exact terms.

### Does the app upload my downloads to a server?

No. The pages you download, cookies and download URLs are only used on your local computer for parsing and downloading. See the [Privacy policy](PRIVACY_POLICY_en.txt) for how license verification and anonymous error diagnostics are handled.

### Can I paste logs into a GitHub Issue?

Yes, but **redact them first**. Do not post license keys, machine codes, cookies, personal parameters in full URLs, order numbers, phone numbers or other sensitive information. Keep only what is needed for troubleshooting: timestamps, stages and error codes.

## Where else can I send feedback?

- [GitHub Issues](https://github.com/wen18a-sys/video-downloader/issues) (please use a template)
- Email: 86564346@qq.com
- Website: <https://downvid.cn>

