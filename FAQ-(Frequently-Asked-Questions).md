# ❓ FAQ (Frequently Asked Questions)

Encountering a problem? Check here for common solutions.

### Q: My tray icon status is Red (Not Connected). What do I do?
A **Red** status means the app cannot connect to the Notion API.

1.  **Check Your Token:** Is your "Internal Integration Token" correct? Go to `Manage Notion Token` to re-paste it.
2.  **Check "Share" Settings (Most Common Issue):** Did you "Share" your target Notion page with your "NotionLink" integration? The integration must be explicitly invited to each page it needs to write to. See the [First-Time Setup (Wizard)](First-Time-Setup-(Wizard)) for a video.
3.  **Check Internet:** Do you have an active internet connection? The app cannot reach the Notion API.

### Q: Where do I get the "Internal Integration Token"?
A: This token is the **"Internal Integration Secret"** from Notion's integrations panel.

1.  Go to **[www.notion.so/my-integrations](https://www.notion.so/my-integrations)**.
2.  Click "New integration" and give it a name (e.g., "NotionLink").
3.  On the next page, find the "Secrets" section and copy the "Internal Integration Secret".
4.  Paste this token into the `Manage Notion Token` window in the app.

### Q: New files aren't syncing automatically.
1.  **Try a Manual Upload:** Right-click the tray icon and trigger a manual upload. If this works, the folder watcher (watchdog) may have experienced a temporary error. A simple "Quit" and "Re-launch" of the app will restart the watcher service.
2.  **Is the folder path correct?** Double-check the path in `Manage Folder-Page Mappings`.
3.  **Is your file excluded?** Check your settings in `Manage Folder-Page Mappings`. You may have unintentionally set up an "exclude" filter that is matching your file.
4.  **Check for Errors:** The app might be crashing silently. Check your `error.log` file for details (see [Understanding Log Files](Understanding-Log-Files)).

### Q: My `http://localhost` links appear in Notion, but they don't open the file.
A: This means the link is being created, but your browser can't open it. This is almost always one of two things:

1.  **NotionLink Isn't Running:** The app *must* be running in your system tray. It runs a tiny local server to "serve" the file to your browser. If the app is closed, the link is dead.
2.  **Firewall:** Your Windows Firewall or Antivirus might be blocking the app's internal server. Make sure `NotionLink.exe` is allowed to accept incoming connections.

### Q: Does this upload my files to the internet? Is `http://localhost` safe?
A: **No, your files never leave your computer.**

`http://localhost` is a special address that *always* points back to your own PC. The app runs a tiny, local-only web server. When you click the link, your browser is just fetching the file directly from the NotionLink app running on your own machine. It is 100% local and private.

### Q: Do I need to restart the app after adding a new folder mapping?
A: **No. (This was changed in v4.0).**

NotionLink (v4.3+) uses a modern background threading (`threading.Thread`) architecture. The folder-watching service automatically detects changes to your mappings and updates itself in real-time. You no longer need to restart the app after adding or changing a folder.

### Q: My Antivirus (Windows Defender, etc.) blocked the `.exe`. Is it a virus?
A: **No.** This is a common "false positive."

Because the app is built with PyInstaller (or Nuitka), it bundles the entire Python environment and scripts into a single `.exe` file. Some antivirus heuristics flag this behavior as suspicious. The project is "Source-Available," so the code can be inspected.

You may need to create an exception for `NotionLink.exe` in your antivirus software to allow it to run and monitor folders.

### Q: What is Sentry? Is it tracking me?
A: Sentry is an **anonymous error-reporting service** to help the developer fix crashes.

It is configured for maximum privacy (`send_default_pii=False`). It **does not** send any of your personal files, file names, file content, or Notion page content. It only sends the code-related error message (a "stacktrace") if the application crashes, which helps identify and fix bugs in future versions.

### Q: Can I use this on a Mac or Linux?
A: **Not currently.** NotionLink is built as a native Windows application (using PySide6) and relies on Windows-specific features like the system tray and file path structures. Creating and maintaining a Mac or Linux version would require a complete rewrite.