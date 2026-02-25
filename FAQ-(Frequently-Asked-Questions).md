# ❓ FAQ

### Q: My tray icon is Red 🔴. What do I do?
1. **Check Internet:** Are you online?
2. **Check Token:** Go to dashboard -> Notion Token and ensure it is correct.
3. **Check Sharing:** Did you add the "NotionLink" connection to the specific Notion page? This is the #1 cause of errors.

### Q: What is "Offline Mode" (v4.7)?
If your internet cuts out, NotionLink enters Offline Mode (Gray Icon ⚪).
* **Existing links work:** You can still click `http://localhost` links to open local files (the local server stays running).
* **Sync Queues:** New files are not lost. They are added to a "pending queue" and will automatically upload once the internet reconnects.
* In Offline Mode, NotionLink is not able to push new links to the API, but you may add them using the manual link creation, in which you need to add the link to your Notionpage yourself. (Note that once you are out of Offline Mode, the actual link will still be created (if name doesnt match.))

### Q: My links have `%20` in them. Is that normal?
**Yes (v4.7 Update).** NotionLink now uses proper URL encoding. A file named `My Document.pdf` will have a link ending in `My%20Document.pdf`. This ensures links don't break when containing spaces or special characters.

### Q: Does this upload files to the internet?
**No.** Your files never leave your drive. The link `http://localhost` points back to your own computer. The web server runs locally on your machine, accessible only by you.

### Q: Can I map multiple folders to one page?
Yes. In the "Edit Mapping" dialog, you can add as many folders as you want to a single mapping configuration.

### Q: Do I need to restart after adding a mapping?
**No.** As of v4.0+, the background watchers update immediately when you click Save.