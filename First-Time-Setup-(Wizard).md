# ⚙️ First-Time Setup (Wizard)

When you launch NotionLink for the first time, a Setup Wizard will appear. You must complete this to allow the app to talk to your Notion workspace.

## Step 1: Create Integration Token
The app needs a "password" (Token) to access Notion.
1. Click the **"Open Notion Integrations Page"** button in the wizard (or visit [notion.so/my-integrations](https://www.notion.so/my-integrations)).
2. Click **"+ New integration"**.
3. Name it "NotionLink".
4. Ensure capabilities are set to "Read content" and "Insert content".
5. **Copy** the "Internal Integration Secret" (it starts with `secret_...`).

## Step 2: Paste Token
Paste the secret token into the input field in the NotionLink Wizard.

## Step 3: Share Your Page (Crucial!)
NotionLink cannot see your pages by default. You must explicitly share them.
1. Open the Notion page you want to sync files to.
2. Click the **"..." (three dots)** menu in the top-right.
3. Click **"Add connections"**.
4. Search for "NotionLink" and select it.
   *If you skip this, the app will fail with a 404/Not Found error.*

## Step 4: Settings
* **Autostart:** Check this to start NotionLink automatically with Windows.
* **Error Reporting:** We recommend leaving this **Checked**. It uses Sentry to send *anonymous* crash reports (no personal data/filenames) to help fix bugs.

Click **"Save and Start Application"**. You are now ready to add mappings!