# Welcome to the NotionLink Wiki!

**NotionLink** is a Windows utility that runs silently in your system tray, building a bridge between your local file system and your Notion workspace.

It solves one key problem: Notion cannot link directly to local files (e.g., `C:\Documents\MyProject.pdf`).

## The Problem
Until now, you had to either upload files directly to Notion (consuming storage and creating duplicates) or use `file://` links, which are often blocked by browsers and unclickable in the Notion desktop app.

## The Solution
NotionLink creates clickable `http://localhost` links for your files. When you click one of these links in Notion, NotionLink intercepts the request and simply opens the **local file** with your default program.

Additionally, it acts as a "Watchdog": it monitors folders you specify and automatically adds links for any new files directly to your Notion pages.

## Getting Started (Quick Navigation)

New here? Here are the most important pages to get you up and running:

1. ➡️ **[Installation](Installation)**
   Download the latest `.exe` file and learn where to store it.
2. ⚙️ **[First-Time Setup (Wizard)](First-Time-Setup-(Wizard))**
   A step-by-step guide on how to create your Notion token and configure the app.
3. 🗺️ **[Mappings: The Core Feature](Mappings:-The-Core-Feature)**
   Learn how to connect a local folder to a Notion page to automatically sync files.

## All Topics

### 🚀 User Guide
* [Installation](Installation)
* [First-Time Setup (Wizard)](First-Time-Setup-(Wizard))
* [Basic Usage (Tray Menu & Dashboard)](Basic-Usage-(Tray-Menu-&-Dashboard))
* [Mappings: The Core Feature](Mappings:-The-Core-Feature)

### ✨ Advanced Topics
* [Multi-Device Sync (Google Drive, OneDrive, etc.)](Multi-Device-Sync-(Google-Drive,-OneDrive,-etc.))
* [Manual Backfill (Start Manual Upload)](Manual-Backfill-(Start-Manual-Upload))

### 🐞 Troubleshooting & Support
* [FAQ (Frequently Asked Questions)](FAQ-(Frequently-Asked-Questions))
* [Understanding Log Files](Understanding-Log-Files)
* [Reporting a Bug](Reporting-a-Bug)

### 🛠️ For Developers
* [Architecture (v4.7)](Architecture-(v4.7))
* [License & Contributions](License-&-Contributions)