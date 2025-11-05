# Welcome to the NotionLink Wiki!

**NotionLink** is a Windows utility that runs silently in your system tray, building a bridge between your local file system and your Notion workspace.

It solves one key problem: Notion cannot link directly to local files (e.g., `C:\Documents\MyProject.pdf`).

![NotionLink Tray Menu](https://gdurl.com/gYfT)

### The Problem
Until now, you had to either upload files directly to Notion (consuming storage and creating duplicates) or use `file://` links, which are often unclickable in Notion.

### The Solution
NotionLink creates clickable `http://localhost` links for your files. When you click one of these links in Notion, NotionLink intercepts the request and simply opens the *local file* with your default program.

Additionally, it can monitor folders and automatically add links for new files to a specific Notion page.

---

## What is this Wiki for?

The `README.md` on the main project page provides a quick overview. This Wiki serves as the **complete user manual**.

Here you will find detailed setup instructions, explanations for all features, advanced use cases, and troubleshooting help.

---

## Getting Started (Quick Navigation)

New here? Here are the most important pages to get you up and running as quickly as possible:

* **1. ➡️ [Installation](Installation)**
    * *Download the latest `.exe` file and learn where to best store it.*
* **2. ⚙️ [First-Time Setup (Wizard)](First-Time-Setup-(Wizard))**
    * *A step-by-step guide on how to create your Notion token and configure the app on its first launch.*
* **3. 🗺️ [Mappings: The Core Feature](Mappings:-The-Core-Feature)**
    * *Learn how to connect a local folder to a Notion page to automatically sync files.*

---

## All Topics (Table of Contents)

### 🚀 User Guide
* [Installation](Installation)
* [First-Time Setup (Wizard)](First-Time-Setup-(Wizard))
* [Basic Usage (Tray Menu & Dashboard)](Basic-Usage)
* [Mappings: The Core Feature](Mappings:-The-Core-Feature)

### ✨ Advanced Topics
* [Multi-Device Sync (Google Drive, OneDrive, etc.)](Multi-Device-Sync-(Google-Drive,-OneDrive,-etc.))
* [Manual Backfill (Start Manual Upload)](Manual-Backfill-(Start-Manual-Upload))

### 🐞 Troubleshooting & Support
* [FAQ (Frequently Asked Questions)](FAQ-(Frequently-Asked-Questions))
* [Understanding Log Files (`notionlink.log` vs. `error.log`)](Understanding-Log-Files)
* [Reporting a Bug (Bug Report Workflow)](Reporting-a-Bug)

### 🛠️ For Developers
* [Architecture (v4.3)](Architecture-(v4.3))
* [Build Process (PyInstaller)](Build-Process-(PyInstaller))
* [License & Contributions](License-&-Contributions)

All Wikipages have been AI-generated using Gemini 2.5, we do not guarantee claims made in this.