# ✨ Multi-Device Sync (Google Drive, OneDrive, etc.)

This is an advanced use case that makes NotionLink even more powerful, allowing you to access your files from multiple computers (e.g., your work PC and your home laptop).

## The Problem
By default, a link like `http://localhost:3030/C:/Users/MyUser/file.pdf` only works on the computer that *created* the link (Device A). If you click it on Device B, it won't work because Device B's `localhost` doesn't know about that file.

## The Solution (Concept)
The solution is to use a cloud sync service that **mirrors files locally** on all your devices, such as **Google Drive for Desktop**, **OneDrive**, or **Dropbox**.

The key is to map a folder *inside* your synced cloud directory.

* **Device A** (Desktop) has Google Drive installed, which creates a `G:\` drive.
* You map the folder `G:\My Drive\Projects\` to a Notion page.
* NotionLink on Device A creates a link: `http://localhost:3030/G:/My Drive/Projects/new-file.pdf`.
* **Device B** (Laptop) *also* has Google Drive installed, and it *also* creates a `G:\` drive.
* When you click the link in Notion on Device B, NotionLink (running on Device B) intercepts it. It looks for `G:\My Drive\Projects\new-file.pdf`, finds it (because Google Drive synced it), and opens it.

## How-To Guide

1.  **Install a Cloud Sync Client:** On **all** your computers, install a service like Google Drive for Desktop or OneDrive.
2.  **Ensure Identical Paths (If Possible):** Configure the client to use the same path or drive letter on all machines. For example, configure Google Drive to use the `G:\` drive on all devices.
3.  **Install NotionLink:** Install and configure NotionLink with the *same* Notion token on **all** your computers.
4.  **Create the Mapping:** On your main computer, [create a mapping](Mappings:-The-Core-Feature) to a folder *inside* your cloud drive (e.g., `G:\My Drive\University\PDFs`).
5.  **Let it Sync:** Wait for the cloud service to sync this new file link to your Notion page and for the file itself to sync to your other devices.
6.  **Test:** Open Notion on your second device and click the link. It should open the local copy of the file, which was synced by your cloud service.