# FAQ

> English | [简体中文](faq.md)

## Installation and running

### Windows says "Unknown publisher" or SmartScreen blocks the installer

The installer has no commercial code-signing certificate, so Windows may show "Unknown publisher". Confirm the file came from this repository's Releases or the official site <https://downvid.cn/download>; after that you can choose "More info → Run anyway".

Do not download repackaged installers from third-party download sites.

### Which Windows versions are supported?

Windows 10 / Windows 11 (64-bit). Older systems have not been tested and are not guaranteed to work.

### Are macOS, Linux or mobile supported?

No. DownVid is a Windows desktop application. Mobile share links copied from Douyin, Kuaishou and similar apps can be sent to the Windows app for download.

### How do I update?

Download the latest installer from [Releases](https://github.com/wen18a-sys/video-downloader/releases) or the official site and install it over the existing version. After updating browser-extension files, click Reload on the extension management page — see [Browser extension](browser-extension.en.md).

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

See [Browser extension](browser-extension.en.md) for more.

### How do I configure a proxy?

Open the app's settings, enable the proxy option, choose the SOCKS5 / HTTP / HTTPS protocol that matches your proxy software, then enter the host and port. Leave it off if you do not need a proxy.

### Are magnets and netdisks supported?

BT / magnet links and torrent files are supported (through bundled components). Baidu Netdisk, Quark Netdisk and Xunlei Netdisk share pages are supported after signing in to the netdisk account; download the whole share or select only some files in a folder.

### Why is a high quality such as 4K / 8K not available?

The highest available quality depends on the platform, the video itself, the account permissions and the current sign-in state. The app shows the formats that are actually available after parsing; qualities that are not offered are not shown.

## Licensing, privacy and open source

### Is the software open source? Where is the source code?

The application itself is closed-source shared software; its source code is not published. The bundled third-party open-source components, their licenses and source links are listed under [Third-party components](third-party-notices.en.md) and in the [licenses repository](https://github.com/wen18a-sys/licenses).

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
