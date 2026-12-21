# Browser extension

The browser extension sends the page you are viewing to the desktop app in one click, and passes the site's sign-in information (cookies) to the local app for that parsing and download only.

Supported on **Google Chrome** and **Microsoft Edge**. Install it separately in each browser; do not load the same copy twice in both browsers at once.

> English | [简体中文](browser-extension.md)

## Load the extension

### 1. Launch the app once first

After installing the desktop app, **launch it once** and wait for the main window (about 3–5 seconds). The first launch creates the extension folder; it stays after you close the app.

The extension folder is usually:

```text
%USERPROFILE%\.video_downloader\extension
```

Paste that path into File Explorer's address bar to open it; you should see `manifest.json` directly inside. The app's log or status bar may show the actual path — use the one shown in the app.

If the folder does not exist, the app has not been launched successfully yet, or the current Windows user is different from the one who launched it.

### 2. Chrome

1. Type `chrome://extensions/` in the address bar (do not use a web search box).
2. Turn on Developer mode at the top right.
3. Click "Load unpacked".
4. Select the `%USERPROFILE%\.video_downloader\extension` folder.
5. Click the Extensions puzzle icon in the toolbar and pin DownVid to the toolbar.

### 3. Edge

1. Type `edge://extensions/` in the address bar.
2. Turn on Developer mode on the left.
3. Click "Load unpacked".
4. Select the `%USERPROFILE%\.video_downloader\extension` folder.
5. Show the extension on the toolbar from the Extensions menu.

> If you previously installed the store version or another copy, disable or remove it first. Two active copies may take over the page twice: two floating buttons may appear, or the same task may be sent twice.

## Send a download task

1. Open a video page in the browser and sign in to the site (for example, YouTube).
2. After the page loads, click the floating button on the page, or click the extension icon and then "Send to downloader" / "Send page".
3. The desktop app receives the task and shows the parsed result. Choose a quality and start the download.

Make sure the desktop app is running before sending.

## Update the extension

The extension files may be updated together with the app. Updating has two steps: update the files, then make the browser reload them.

1. Update the desktop app or the extension files as prompted by the app.
2. Open `chrome://extensions` or `edge://extensions`.
3. On the extension card, click the circular Reload button (its location varies by browser version).
4. Refresh any open video pages, then send the task again.

Updating files in the same path normally does not require removing and reinstalling the extension. Reload Chrome and Edge separately. If you update the app but do not reload the extension, the old extension may still be running.

## Troubleshooting

- **Cannot find the extension folder**: launch the desktop app once and wait for the main window; then enter `%USERPROFILE%\.video_downloader\extension` in File Explorer's address bar.
- **"Manifest file is missing"**: wrong folder. Select the `extension` folder that **directly contains `manifest.json`** — not a ZIP and not its parent folder.
- **No floating button / sending fails**: make sure the desktop app is running and the extension is enabled; reload the extension, refresh the video page and try again.
- **Two buttons / the same task is sent twice**: disable or remove the other installed copy (for example, a store version).
- **Browser policy does not allow loading extensions**: managed company or school computers may block Developer mode or local extensions; contact your administrator.
- **Links to browser settings pages do nothing**: copy `chrome://extensions/` or `edge://extensions/` into the address bar and press Enter.

The extension only sends the information it reads to the desktop app over the local loopback interface, not to our servers. See the [Privacy policy](PRIVACY_POLICY_en.txt).
