# 🔄 Manual Backfill

~~The automatic watcher only sees *new* files or changes. It does not look at files that were already there before you started the app.~~
As of v4.7, all files in a watched directory is automatically transfered in the Notionpage, including files that have been placed there while the app was not running.

**Manual Backfill** forces a scan of an entire folder to upload everything.

## When to use it
* ~~1. **Initial Setup:** You just mapped a folder that already contains 500 files.~~
* ~~2. **After Downtime:** You added files while NotionLink was closed.~~
* 3. **Troubleshooting:** You suspect a file was missed.

## How to use it
1. Open the Dashboard or Tray Menu.
2. Click **"Manual Upload"**.
3. Select the specific folder mapping you want to scan.
4. The app will queue all files.
   * *Note:* It checks the cache first, so it won't create duplicate links if the file is already linked on the page.
