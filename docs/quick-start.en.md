# Quick start

This page explains how to install DownVid and complete your first download. See the [FAQ](faq.en.md) for more questions.

> English | [简体中文](quick-start.md)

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

The current release is **v3.6.11**, named `DownVid_Setup_v3.6.11.exe`. The Release notes list the installer size and SHA-256.

### Run the installer

1. Double-click `DownVid_Setup_v3.6.11.exe`.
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

The extension reads the current page and sends tasks to the local desktop app with one click. For full steps, path details and troubleshooting, see [Browser extension](browser-extension.en.md).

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

After the extension files are updated, also click the Reload button on the extension card in `chrome://extensions` / `edge://extensions` and refresh any open video pages. See [Browser extension](browser-extension.en.md).

## Uninstall

Windows 11: open Settings → Apps → Installed apps, find "清夜视频下载助手" and select Uninstall.
Windows 10: open Settings → Apps → Apps & features, find and uninstall it.

To only disable the browser side, turn off or remove the extension at `chrome://extensions` or `edge://extensions`.

## Next

- [FAQ](faq.en.md)
- [Browser extension](browser-extension.en.md)
- [Privacy policy](PRIVACY_POLICY_en.txt)
