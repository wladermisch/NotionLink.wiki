# 🏗️ Architecture (v4.7)

NotionLink underwent a massive refactoring in v4.6, moving from a monolithic script to a modular package structure.

### Project Structure (`src/`)
* **`core.py`**: Foundation. Handles config loading, logging, and global error handling (`sys.excepthook`).
* **`notion.py`**: API Layer. Handles all Notion API calls, token validation, and the new **Startup Sync** logic.
* **`server.py`**: Infrastructure. Runs the `http.server` (port 3030) and the `watchdog` file monitor.
* **`ui_main.py`**: The Dashboard & Tray App. Built with PySide6.
* **`ui_dialogs.py`**: All popup windows (Wizard, Mappings, Token Manager).
* **`NotionLink.pyw`**: Entry point. Extremely lightweight (~100 lines), just initializes the modules.

### Threading Model
NotionLink uses a strict separation to keep the UI responsive:
* **Main Thread:** Runs the PySide6 GUI event loop.
* **Background Threads (Daemon):**
  * `http.server`: Serving local files.
  * `watchdog`: Monitoring file system events.
  * `status_check`: Periodically checking API connection.
  * `upload_worker`: Handling queued uploads (Offline Mode logic).

### Error Handling
* **User Errors** (e.g., Wrong Token) trigger a yellow UI notification.
* **App Bugs** trigger a red UI notification and (if enabled) an anonymous Sentry report.