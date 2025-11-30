# 📄 Understanding Log Files

Logs are located in the same folder as your `NotionLink.exe`.

### 1. `notionlink.log` (Info Log)
Contains general activity.
* "File detected: X"
* "Upload successful"
* "Server started on port 3030"
You can view this live in the **Dashboard**.

### 2. `error.log` (Error Log)
Contains technical details of crashes or failures.
* If the app behaves weirdly, check this file.
* If you report a bug, please attach this file.

*Privacy Note:* Logs are stored locally. They are only sent to the developer if you explicitly enabled "Error Reporting" (Sentry) in the settings.