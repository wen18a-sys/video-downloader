# 浏览器扩展

> 简体中文 | [English](browser-extension.md#english)

浏览器扩展用于把正在浏览的页面一键发送给桌面程序，并把当前站点的登录信息（Cookies）随任务交给本机程序，只用于本次解析和下载。

适用于 **Google Chrome** 与 **Microsoft Edge**。两个浏览器需要分别安装；不要在两个浏览器里同时重复加载同一套扩展。

## 加载扩展

### 1. 先启动一次程序

安装好桌面程序后，**先启动一次**，等主界面出现（约 3–5 秒）。首次启动会生成扩展目录，之后即使关闭程序，这个目录也会保留。

扩展目录通常为：

```text
%USERPROFILE%\.video_downloader\extension
```

在资源管理器地址栏粘贴上面的路径即可打开；打开后应直接看到 `manifest.json`。程序的日志或状态栏可能显示实际路径，以程序中显示的为准。

如果这个路径不存在，说明程序还没有成功启动过，或者当前 Windows 用户不是之前启动程序的用户。

### 2. Chrome

1. 在地址栏输入并打开 `chrome://extensions/`（不要用网页搜索框）。
2. 打开右上角的“开发者模式”。
3. 点击“加载已解压的扩展程序”。
4. 选择 `%USERPROFILE%\.video_downloader\extension` 文件夹。
5. 点击浏览器工具栏的扩展拼图图标，把“清夜视频下载助手”固定到工具栏。

### 3. Edge

1. 在地址栏输入并打开 `edge://extensions/`。
2. 打开左侧的“开发人员模式”。
3. 点击“加载解压缩的扩展”。
4. 选择 `%USERPROFILE%\.video_downloader\extension` 文件夹。
5. 在工具栏的扩展菜单中，把本扩展显示到工具栏。

> 如果之前装过应用商店版或其它版本的扩展，请先在扩展管理页停用或移除它。两个版本同时启用可能重复接管页面，表现为悬浮按钮出现两个，或同一任务被发送两次。

## 发送下载任务

1. 在浏览器里打开视频页面并登录站点账号（如 YouTube）。
2. 页面加载完成后，点击页面上的悬浮按钮；也可以点击扩展图标，再点击“发送到下载器”/“发送页面”。
3. 桌面程序收到任务后会显示解析结果，选择清晰度并开始下载。

发送前请确保桌面程序正在运行。若扩展提示连接失败，见下方排查。

## 更新扩展

程序更新后，扩展文件也可能更新。更新时需要“更新文件”和“让浏览器重载”两个步骤：

1. 完成客户端更新，或按客户端提示更新扩展文件。
2. 打开 `chrome://extensions` 或 `edge://extensions`。
3. 找到本扩展的卡片，点击圆形的“重新加载”按钮（位置随浏览器版本变化）。
4. 刷新已经打开的视频网页，然后再发送任务。

同一路径下的更新一般不需要删除扩展重装。Chrome 和 Edge 要分别重新加载。只更新程序而不重新加载扩展，旧扩展可能仍在运行。

## 排查

- **找不到扩展文件夹**：先启动一次桌面程序，等主界面出现；然后在资源管理器地址栏输入 `%USERPROFILE%\.video_downloader\extension`。
- **加载时提示缺少清单文件**：选错了目录。要选择**直接包含 `manifest.json`** 的 `extension` 文件夹，不要选 ZIP，也不要选上一级目录。
- **悬浮按钮没出现或发送失败**：确认桌面程序正在运行、扩展已启用；重新加载扩展并刷新视频页面后再试。
- **按钮出现两次 / 同一任务发送两次**：停用或移除另一个已安装的副本（例如应用商店版）。
- **浏览器策略不允许加载扩展**：公司或学校管理的电脑可能禁止“开发者模式”或加载本地扩展，需要联系管理员。
- **让浏览器打开设置页的链接没反应**：手动把 `chrome://extensions/` 或 `edge://extensions/` 复制到地址栏按 Enter。

扩展读取的信息仅通过本机回环地址发送给桌面程序，不发送到我们的服务器。更多说明见 [隐私政策](PRIVACY_POLICY.txt)。

---

<a id="english"></a>

# Browser extension

The browser extension sends the page you are viewing to the desktop app in one click, and passes the site's sign-in information (cookies) to the local app for that parsing and download only.

Supported on **Google Chrome** and **Microsoft Edge**. Install it separately in each browser; do not load the same copy twice in both browsers at once.

> English | [Chinese](browser-extension.md)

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

