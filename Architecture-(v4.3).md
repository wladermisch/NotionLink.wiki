# 🏛️ Architecture (v4.3)

This page provides a high-level technical overview of how NotionLink (v4.3+) is built.

## Core Philosophy: Stability
Early versions (v2) used `QThread` (part of PySide6/PyQt) to run background tasks, which led to intermittent and hard-to-debug crashes.

The v4 architecture was designed to fix this by creating a **strict separation** between the background logic (backend) and the user interface (frontend).

## Backend: Standard Python `threading`
All long-running and background tasks run exclusively in standard, native Python `threading.Thread` objects, which are set as daemons (`daemon=True`).

This includes:
* **The HTTP Server:** A `http.server` instance that listens for `localhost:3030` requests.
* **The Watchdog Observer:** A `watchdog.observers.Observer` instance that monitors mapped folders for file changes.
* **Startup Syncs:** Any initial "backfill" tasks (`run_startup_sync`) run in their own threads so they don't block the UI.

This approach is highly stable and avoids the conflicts that `QThread` was causing with the main application event loop.

## Frontend: PySide6
The entire graphical user interface (GUI) runs *only* on the main application thread. This is a requirement for PySide6 (Qt).

This includes:
* **`NotionLinkTrayApp`:** The main `QApplication` and `QSystemTrayIcon` instance.
* **`MainDashboardWindow`:** The central dashboard (a `QWidget`) where settings and actions are managed.
* **All Dialogs:** The mapping editor, token manager, and path converter dialogs.

Communication from the backend (e.g., "a new file was found") to the frontend (e.g., "show a notification") is handled safely using PySide's **signals and slots** mechanism.