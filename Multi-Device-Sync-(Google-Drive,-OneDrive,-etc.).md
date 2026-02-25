# ☁️ Multi-Device Sync

This advanced setup allows you to click a link on your Laptop and open a file that resides on your Desktop (provided the file is synced).

## The Concept
`localhost` links always point to the computer you are currently using. To make this work across devices, the file path must exist on **both** computers (and at the exact same place).

## How to Set It Up
1. **Use a Cloud Service:** Install OneDrive, Google Drive, or Dropbox on both Computer A and Computer B.
2. **Match the Paths:** Ensure the synced folder has the same path on both.
   * *Example:* `C:\Users\User\OneDrive\Documents`
3. **Install NotionLink on Both:** Install the app on both computers and use the **same Notion Token**.
4. **Map on One:** Create the mapping on Computer A.
   * *Map:* `C:\Users\User\OneDrive\Documents` -> `Notion Page X`
5. **Sync:** Add a file on Computer A. NotionLink adds the link. OneDrive syncs the file to Computer B.
6. **Access:** When you open Notion on Computer B and click the link, NotionLink (running on B) finds the file in the synced folder and opens it.
(Make sure that both files are available on the Computer, so the Operating System can open this file right away.)

This was already tested with Google Drive, it worked without problems.