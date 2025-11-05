# 💾 Installation

You can get NotionLink up and running in two ways. For most people, the first option (using the pre-built `.exe`) is the fastest and easiest method.

## For Users (Recommended, Binary)

This is the recommended method for most users.

1.  Download the latest `NotionLink_vX.X.exe` from the **[Releases Page](https://github.com/wladermisch/NotionLink/releases)**.
2.  Place the `.exe` in a **permanent location**. This is very important. Good examples are `C:\Program Files\NotionLink\` or `C:\Users\YourName\Tools\NotionLink\`.
    > **Warning:** Do *not* run it directly from your `Downloads` folder, as the application stores its configuration file (`config.json`) in the same directory. If you move the `.exe` later, it will lose its settings.
3.  Run `NotionLink.exe`.
4.  On the first launch, you will be guided by the [First-Time Setup (Wizard)](First-Time-Setup-(Wizard)).

## For Developers (from Source)

If you are a developer and want to run the app directly from the Python source code:

1.  Clone this repository:
    ```bash
    git clone [https://github.com/wladermisch/NotionLink.git](https://github.com/wladermisch/NotionLink.git)
    ```
2.  Navigate into the folder and create a virtual environment:
    ```bash
    cd NotionLink
    python -m venv .venv
    ```
3.  Activate the virtual environment:
    ```bash
    .venv\Scripts\activate
    ```
4.  Install all required dependencies:
    ```bash
    pip install -r requirements.txt
    ```
5.  Run the script (using `.pyw` to avoid the console window):
    ```bash
    python NotionLink.pyw
    ```