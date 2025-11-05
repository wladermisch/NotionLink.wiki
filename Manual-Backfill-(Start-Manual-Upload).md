# 🔄 Manual Backfill (Start Manual Upload)

This page explains the "Notion: Start Manual Upload" action, available from the tray menu and the main dashboard.

## What is it?
A "backfill" is the process of scanning an *entire* mapped folder and uploading links for **all existing files** within it, not just new ones.

The automatic file watcher (`watchdog`) only reacts to *new* files or *modified* files. It does not scan all existing files every time. The manual backfill is how you trigger this full scan.

## When should I use this?

You should use this feature in a few specific cases:

1.  **After Adding a New Mapping:** You just mapped your `C:\Projects` folder, which already has 100 files in it. The file watcher won't see them. Run a manual backfill on that mapping to upload links for all 100 existing files.
2.  **On First-Time Startup:** The app automatically runs a "startup sync" (which is a backfill) when it first launches. But if it was interrupted or failed, you can re-run it manually.
3.  **If You Think Files Were Missed:** If you added files while NotionLink was closed, you can run a manual backfill to catch any files that were missed.

The app is smart about this: it uses a built-in cache (`link_cache`) to check for duplicates, so it will not upload a link if one for that file already exists on the page.