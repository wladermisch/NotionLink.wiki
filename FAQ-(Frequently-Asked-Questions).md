# ❓ FAQ (Frequently Asked Questions)

Encountering a problem? Check here for common solutions.

### Q: My Notion Status is Red (Not Connected). What do I do?
A **Red** status means the app cannot connect to the Notion API.

1.  **Check Your Token:** Is your "Internal Integration Token" correct? Go to `Manage Notion Token` to re-paste it.
2.  **Check "Share" Settings:** Did you "Share" your Notion page with your "NotionLink" integration? This is the most common reason for failure. See [First-Time Setup (Wizard)](First-Time-Setup-(Wizard)).
3.  **Check Internet:** Do you have an active internet connection?

### Q: New files aren't syncing automatically.
1.  **Did you restart the app?** After adding a new mapping, you **must** restart NotionLink (Quit and re-open) for it to monitor the new folder.
2.  **Is the folder correct?** Double-check the path in `Manage Folder-Page Mappings`.
3.  **Is Sentry enabled?** The app might be crashing silently. Check your `error.log` file (see [Understanding Log Files](Understanding-Log-Files)).

### Q: Why do I have to restart the app after adding a mapping?
A: This is a technical requirement for the `watchdog` library. To start "watching" a new folder, the observer service must be completely stopped and re-initialized with the new list of paths. A simple "Quit" and "Restart" is the safest way to ensure this.

### Q: My Antivirus (Windows Defender, etc.) blocked the `.exe`. Is it a virus?
A: **No.** This is a common "false positive" that happens with applications built using PyInstaller. Because PyInstaller bundles Python and all its scripts into a single `.exe`, some antivirus heuristics flag it as suspicious.

You must create an exception for `NotionLink.exe` in your antivirus software.

### Q: Can I use this on a Mac or Linux?
A: **Not currently.** NotionLink is built as a Windows application (using PySide6 and `pywin32`) and relies on Windows-specific features like the system tray and autostart shortcuts (`.lnk`).