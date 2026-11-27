# 🚀 Quick Start Guide

**Get Net Worth Manager running in ~15 minutes** with just a Google account.

This guide sets up the **core app only** — the Apps Script backend with its built-in web interface. No Firebase, no mobile app, no CI/CD. You can add those later if you want (see [FULL-SETUP.md](FULL-SETUP.md)).

---

## Prerequisites

- A Google account (Gmail)
- A web browser
- ~15 minutes

> [!NOTE]
> Everything runs under your Google account. The app creates a Google Sheet in your Drive as its database — you can open it anytime and see all your data as a normal spreadsheet.

---

## Step 1: Download the Release Files

1. Go to the **[Latest Release](https://github.com/nozelrosario/net-worth-manager-releases/releases/latest)**
2. Download all four files:
   - `Code.gs`
   - `Drive.gs`
   - `Index.html`
   - `appsscript.json`

> [!TIP]
> You can verify file integrity using the `checksums.sha256` file:
> ```bash
> sha256sum -c checksums.sha256
> ```

---

## Step 2: Create a Google Apps Script Project

1. Go to [script.google.com](https://script.google.com)
2. Click **"New Project"**
3. Click the project name ("Untitled project") at the top and rename it to **"Net Worth Manager"**

<!-- ![Create Project Screenshot](setup/screenshots/01-create-project.png) -->

---

## Step 3: Copy Backend Files

### 3a. Replace Code.gs
1. You'll see a default `Code.gs` file — click on it
2. **Select all** the existing content (Ctrl+A) and **delete** it
3. Open the downloaded `Code.gs` file in a text editor
4. **Copy the entire contents** and **paste** into the Apps Script editor

### 3b. Add Drive.gs
1. Click the **"+"** button next to "Files" in the left panel
2. Select **"Script"**
3. Name the new file **`Drive`** (it will auto-add `.gs`)
4. Paste the contents of the downloaded `Drive.gs`

### 3c. Add Index.html
1. Click the **"+"** button again
2. Select **"HTML"**
3. Name the new file **`Index`** (it will auto-add `.html`)
4. **Select all** default content and **delete** it
5. Paste the contents of the downloaded `Index.html`

> [!WARNING]
> `Index.html` is large (~850KB). Your browser may lag briefly while pasting. This is normal — it's the entire bundled React app.

### 3d. Update the Manifest (appsscript.json)
1. In the left panel, click the **gear icon** (⚙️ Project Settings)
2. Check **"Show 'appsscript.json' manifest file in editor"**
3. Go back to the Editor (< > icon in left panel)
4. Click on `appsscript.json`
5. **Replace its entire content** with the downloaded `appsscript.json`

---

## Step 4: Deploy as a Web App

1. Click **"Deploy"** → **"New deployment"** (top right)
2. Click the **gear icon** (⚙️) next to "Select type" → choose **"Web app"**
3. Fill in:
   - **Description**: `Initial deployment`
   - **Execute as**: **Me** (your email)
   - **Who has access**: **Anyone**
4. Click **"Deploy"**
5. Click **"Authorize access"** when prompted

### Authorization Flow
Google will show a consent screen. Since this is YOUR script in YOUR account, it's completely safe:

1. **Choose your Google account**
2. You may see **"Google hasn't verified this app"** → Click **"Advanced"** → **"Go to Net Worth Manager (unsafe)"**
3. **Review the permissions** (Sheets, Drive, Email — all needed for the app to function) → Click **"Allow"**

> [!IMPORTANT]
> The "unsafe" warning appears because this is a personal script, not a verified published app. Since YOU wrote/deployed this code to YOUR account, this is perfectly safe. See [SECURITY.md](SECURITY.md) for a detailed explanation of each permission.

4. **Copy the deployment URL** — this is your app URL! It looks like:
   ```
   https://script.google.com/macros/s/AKfycb.../exec
   ```

---

## Step 5: Open Your App

1. **Open the deployment URL** in your browser
2. On first launch, the app will:
   - ✅ Create a Google Sheet named **"Net Worth Manager Database"** in your Drive
   - ✅ Set up all required database tabs (Assets, Transactions, Team, Settings, etc.)
   - ✅ Set you as the admin
3. **Verify your email** via OTP when prompted
4. 🎉 **You're in!**

---

## What's Next?

### Start Using the App
- **Dashboard**: See your net worth at a glance
- **Assets**: Add your bank accounts, investments, property, gold
- **Spends**: Track daily expenses and transactions
- **Safe**: Store important documents securely in Google Drive
- **Settings**: Configure preferences, add Gemini AI key

### Optional: Add Google Gemini AI
For AI-powered features (natural language transaction entry, portfolio insights):
1. Go to [aistudio.google.com](https://aistudio.google.com)
2. Click **"Get API Key"** → **"Create API key"**
3. Copy the key
4. In the app, go to **Settings** → **Gemini API Key** → paste and save

### Optional: Add More Components
See [FULL-SETUP.md](FULL-SETUP.md) for:
- 🌐 **Firebase Hosting** — Get a nicer URL (e.g., `your-app.web.app`)
- 📱 **Mobile App** — Install the Android APK
- 🔄 **CI/CD** — Automated deployments via GitHub Actions

---

## Verifying Your Setup

After setup, verify everything is working:

| Check | How |
|-------|-----|
| App loads | Open deployment URL — you see the login screen |
| Database created | Check Google Drive for "Net Worth Manager Database" spreadsheet |
| Auth works | Complete email OTP verification |
| Sheets access | Add a test asset and verify it appears in the spreadsheet |
| Drive access | Upload a test document to Family Safe |

---

## Updating to a New Version

When a new release is available:
1. Download the new release files
2. Open your Apps Script project at [script.google.com](https://script.google.com)
3. Replace the contents of `Code.gs`, `Drive.gs`, `Index.html`, and `appsscript.json`
4. Deploy → Manage deployments → Edit (✏️) the existing deployment → Version: **New version** → Deploy

Your data in Google Sheets is untouched — updates only change the app code.

> See [UPDATING.md](UPDATING.md) for detailed update instructions.
