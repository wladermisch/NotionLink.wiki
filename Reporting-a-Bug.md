# 🐞 Reporting a Bug

Found a bug? We want to fix it! You can help by providing high-quality information.

There are two ways the app reports errors:

1.  **Automatic (via Sentry):** If you enabled "Error Reporting" during setup, the app will automatically send an **anonymous** crash report if it encounters an unhandled exception.
    * **Privacy:** This report **does not** include your IP address, username, Notion token, or any file paths (thanks to `send_default_pii=False`). It only sends the "stack trace" (the line of code that broke).
2.  **Manual (via GitHub Issues):** This is for more complex bugs that don't cause a full crash.

## How to Submit a Good Bug Report

1.  Go to the [GitHub Issues Page](https://github.com/wladermisch/NotionLink/issues).
2.  Click "New Issue".
3.  Provide a clear title (e.g., "App crashes when converting clipboard path").
4.  In the description, please provide:
    * **What you did:** (e.g., "1. I copied a path. 2. I right-clicked the tray. 3. I clicked 'Convert Clipboard Path'.")
    * **What you expected:** (e.g., "I expected a new link in my clipboard.")
    * **What happened instead:** (e.g., "The tray icon disappeared.")
5.  **This is the most important part:** Find your `error.log` file (see [Understanding Log Files](Understanding-Log-Files)) and **drag-and-drop the file** into the issue to attach it.

> **Privacy Consent:** By manually attaching your `error.log` to a public GitHub issue, you are giving your consent to share the debugging information it contains (which includes your username and machine ID). This information is often essential for fixing the bug.