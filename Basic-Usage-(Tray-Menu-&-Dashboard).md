# 🖱️ Basic Usage (Tray Menu & Dashboard)

NotionLink lives in your Windows system tray (the area next to your clock). You may need to click the small `^` arrow to see it.

## The Tray Icon

* **Left-Click:** Opens the **Main Dashboard**. This window is the central hub for managing settings, toggling autostart/error reporting, and accessing all actions in one place.
* **Right-Click:** Opens the traditional **Context Menu** for quick actions.



## The Context Menu (Right-Click)

This menu provides quick access to the app's core functions:

* **Notion: [Status]:** Shows your connection status (Green, Red, or Gray). Clicking this will force a re-check of the connection to the Notion API.
* **Convert Path:** Opens a dialog where you can paste a Windows path (like `C:\...`) and get back a `http://localhost:3030/...` link.
* **Convert Clipboard Path:** Instantly reads the path in your clipboard, converts it to a `localhost` link, and copies the new link back to your clipboard.
* **Notion: Start Manual Upload:** Lets you select one of your mapped folders to trigger a "backfill". The app will scan this folder and upload links for *all* files found, skipping any duplicates. See [Manual Backfill](Manual-Backfill-(Start-Manual-Upload)).
* **Manage Folder-Page Mappings:** Opens the mapping editor. This is the heart of the app. See [Mappings: The Core Feature](Mappings:-The-Core-Feature).
* **Manage Notion Token:** Opens a dialog to update or change your Notion token.
* **Start with Windows:** Toggles the autostart feature on or off.
* **Quit:** Shuts down the application (stops the server and file monitoring).