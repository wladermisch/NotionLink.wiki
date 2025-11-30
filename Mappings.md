# 🗺️ Mappings: The Core Feature

A "Mapping" connects a folder on your computer to a page in Notion.
* **Folder:** `C:\Users\You\Documents\ProjectA`
* **Notion Page:** `Project A Dashboard`

When you drop a file into the folder, NotionLink detects it and adds a link to the page.

## Creating a Mapping
1. Open the **Dashboard** or Right-click the tray icon.
2. Select **Manage Page Mappings** (or Database Mappings).
3. Click **"Add New Mapping"**.
4. **Notion Link/ID:** Paste the URL of your Notion page here. The app will try to fetch the page title automatically.
5. **Synced Folders:** Click "Add Folder" to browse for the local folder you want to watch.
6. **Filters:**
   * *Ignore Extensions:* e.g., `*.tmp, *.bak` prevents temporary files from syncing.
   * *Ignore Files:* Specific filenames to skip.

## Full Lifecycle Sync (v4.6+)
In the mapping editor, you will see a checkbox for **"Full Lifecycle Sync"**.
* **✅ Enabled (Default):**
    * **Rename:** If you rename a file locally, the link name in Notion updates automatically.
    * **Delete:** If you delete a file locally, the Notion block is archived (soft deleted).
    * **Move:** Moving a file to a new folder (if tracked) updates the link path.
* **❌ Disabled:** Only *new* files are added. Deletions and renames are ignored.

## Dynamic Database Properties (v4.6+)
When mapping to a **Notion Database**, NotionLink can automatically set up the required schema for you.
1. Select a Database ID in the mapping window.
2. NotionLink checks for: **Name** (Title), **Link** (URL), **Created** (Date), **Modified** (Date), and **Size (Bytes)** (Number).
3. If missing, it prompts you to **"Auto-Create Properties"**.
4. Click Yes, and your database is instantly ready for syncing.