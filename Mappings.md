# 🗺️ Mappings: The Core Feature

The most powerful feature of NotionLink is its ability to **automatically** add links for new files to a specific Notion page. To do this, you must set up a "Mapping."

A mapping simply tells the app: "Watch **this** local folder, and when a new file appears, add a link to it on **this** Notion page."

## How to Manage Mappings

1.  **Right-click** the tray icon and select **"Manage Folder-Page Mappings"** (or open the Dashboard).
2.  Click **"Add New Mapping (Folder + Page)"**.
3.  **Step 1:** Select the **local folder** you want to monitor (e.g., `C:\Users\YourName\Documents\My Project Files`).
4.  **Step 2:** Go to Notion, open the page you want to sync to, and copy the **URL from your browser**.
5.  **Step 3:** Paste the **Notion page link** (e.g., `https://www.notion.so/My-Project-Page-a1b2c3d4...`) into the input field.
6.  Click **"Save"**.
7.  Repeat for any other folders you want to map.

> **IMPORTANT: You Must Restart the App**
> After you add or change a mapping, you **must restart NotionLink** (Quit and re-open it).
>
> **Why?** The file watcher (`watchdog`) service needs to be fully re-initialized to start monitoring the new folder paths. A restart ensures this happens correctly.