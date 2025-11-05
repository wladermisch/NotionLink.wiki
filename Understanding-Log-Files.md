# 📄 Understanding Log Files

If you encounter a problem, your log files are the most important tool for debugging.

## Where to find them
The log files are created automatically in the **same folder** where your `NotionLink.exe` is located.

* `notionlink.log`
* `error.log`

## `notionlink.log`
This file contains general information about the app's activity. It's useful for seeing *what* the app is doing.

**Example entries:**
* `INFO: HTTP server started on port 3030...`
* `INFO: File created: C:\...\new_file.txt. Sending to Notion.`
* `INFO: Connection to Notion API successful.`
* `INFO: Startup sync complete. Found 15 files.`

## `error.log`
This file **only** contains crashes, errors, and unhandled exceptions. If the app crashes or something goes wrong, the details will be here.

> **Privacy Note:** The `error.log` file *does* contain some system information (like your username, hostname, and machine ID) to help with debugging. This file **never** leaves your computer automatically. See [Reporting a Bug](Reporting-a-Bug) for how to use this file.