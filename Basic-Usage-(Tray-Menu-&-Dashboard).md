# 🎮 Basic Usage (Tray Menu & Dashboard)

NotionLink runs quietly in your Windows system tray (near the clock).

## The Dashboard (Left-Click)
Clicking the tray icon opens the **Main Dashboard**. This command center was completely redesigned in v4.6.

### Quick Actions
* **Convert Path to Link:** Paste a local path (e.g., `D:\Photos\Image.jpg`) to generate a clickable `http://localhost...` link.
* **Manual Upload:** Trigger a full scan of a mapped folder to upload existing files.

### Status Panel
The right side of the dashboard shows the app's health:
* **🟢 Connected:** Everything is working.
* **🔴 Connection Error:** Internet or API issues. You will see a **"Retry Connection"** button here.
* **⚪ Offline Mode:** (v4.7+) The app is running locally only. Changes are queued.

### Live Logs
The bottom right shows a live view of the `notionlink.log`, useful for verifying that files are being detected.

---

## The Context Menu (Right-Click)
Right-clicking the tray icon gives you fast access to essentials:

* **Notion Status:** Shows connection color. Click to force a status check.
* **Convert Path to Link:** Opens the conversion tool.
* **Manage Mappings:** Opens the [Mappings Editor](Mappings:-The-Core-Feature).
* **Start with Windows:** Toggle autostart on/off.
* **Quit:** Completely stops the server and background watchers.