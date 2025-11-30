# 💾 Installation

You can get NotionLink up and running in two ways. For most users, the **Binary (.exe)** method is recommended.

## For Users (Recommended)

1. **Download:** Go to the [Releases Page](https://github.com/wladermisch/NotionLink/releases) and download the latest `NotionLink_v4.7.exe`.
2. **Move File:** Place the `.exe` in a **permanent location**.
   * *Good:* `C:\Program Files\NotionLink\` or `C:\Users\YourName\Tools\NotionLink\`
   * *Bad:* Do **not** keep it in your `Downloads` folder. The app creates a `config.json` file next to itself; moving the `.exe` later will lose your settings.
3. **Run:** Double-click `NotionLink.exe`.
4. **Setup:** On the first launch, the [First-Time Setup (Wizard)](First-Time-Setup-(Wizard)) will open automatically.

### ⚠️ Antivirus Warning (False Positive)
When you first run the app, Windows Defender or your antivirus might flag it as "Unrecognized" or a threat.
* **Why?** This happens because the app is built with PyInstaller/Nuitka, which bundles Python scripts into an `.exe`. This behavior is often flagged by heuristics.
* **Fix:** Click **"More Info"** -> **"Run Anyway"**, or add an exception for `NotionLink.exe` in your antivirus settings.

---

## For Developers (From Source)

If you want to run or modify the Python source code directly:

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/wladermisch/NotionLink.git](https://github.com/wladermisch/NotionLink.git)

2. **Create a Virtual Environment:**
   ```bash
   cd NotionLink
   python -m venv .venv
   .venv\Scripts\activate

3. **Install Dependencies:**

   ```bash
   pip install -r requirements.txt

4. **Run the App:**

   ```bash
   # Use .pyw to run without a console window
   python NotionLink.pyw