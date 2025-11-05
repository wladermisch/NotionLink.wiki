# ⚙️ First-Time Setup (Wizard)

When you launch NotionLink for the very first time, it will detect that it hasn't been configured and will automatically open a setup wizard to guide you.

Here is a step-by-step walk-through of that process.

1.  **Create Token:** The app needs an "Internal Integration Token" to communicate with your Notion account.
    * Click the **"Open Notion Integrations Page"** button to go to [your Notion integrations page](https://www.notion.so/my-integrations).
    * Create a "New integration" (e.g., name it "NotionLink").
    * Under "Capabilities," ensure it **"Can read content"** and **"Can insert content"**.
    * Copy the "Internal Integration Token" (it looks like `secret_...`).
2.  **Paste Token:** Paste the secret token you just copied into the input field in the wizard.
3.  **Share:** Go to the Notion page(s) you want the app to access.
    * Click the "..." (ellipsis) menu in the top-right corner.
    * Click "Add connections".
    * Find and select the "NotionLink" integration you just created.
    * **This step is mandatory!** If you don't share the page, the app cannot add links to it.
4.  **Autostart:** Check this box if you want NotionLink to start automatically when you log into Windows. You can change this later from the tray menu.
5.  **Error Reporting:** Leave this box checked to help fix bugs. This sends *anonymous* crash reports via Sentry if the app fails. (See [Reporting a Bug](Reporting-a-Bug) for more privacy details).
6.  **Save and Start:** Click this button. The app will save your token to `config.json` and start the main application in your system tray.

> **Security Warning:**
> Keep your secret token hidden! Never upload your `config.json` file or post your token in issues or any other public place. If you fear your token is compromised, visit the integrations page again to renew it.