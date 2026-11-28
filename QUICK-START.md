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
2. Download all four core files:
   - `Code.gs`
   - `Drive.gs`
   - `Index.html`
   - `appsscript.json`

> [!TIP]
> You can verify file integrity using `checksums.sha256`:
> ```bash
> sha256sum -c --ignore-missing checksums.sha256
> ```

---

## Step 2: Create a Google Apps Script Project

1. Go to [script.google.com](https://script.google.com)
2. Click **"New Project"**
3. Click the project name ("Untitled project") at the top and rename it to **"Net Worth Manager"**

<!-- ![Create Project Screenshot](setup/screenshots/01-create-project.png) -->

---

## Step 3: Copy Backend Files

### 3a. Replace `Code.gs`
1. You'll see a default `Code.gs` file — click on it
2. **Select all** the existing content (`Ctrl+A` / `Cmd+A`) and **delete** it
3. Open the downloaded `Code.gs` file in a text editor
4. **Copy the entire contents** and **paste** into the Apps Script editor
5. Press **`Ctrl+S`** (`Cmd+S` on Mac) to save

### 3b. Add `Drive.gs`
1. Click the **"+"** button next to **Files** in the left panel
2. Select **"Script"**
3. Name the new file **`Drive`** (it will auto-add `.gs`)
4. **Select all** default content, replace it with the contents of downloaded `Drive.gs`, and press **`Ctrl+S`** to save

### 3c. Add `Index.html`
1. Click the **"+"** button again
2. Select **"HTML"**
3. Name the new file **`Index`** *(capital `I`)* (it will auto-add `.html`)
4. **Select all** default content and **delete** it
5. Paste the contents of downloaded `Index.html` and press **`Ctrl+S`** to save

> [!WARNING]
> `Index.html` is large (~890KB). Your browser may lag briefly while pasting. This is normal — it's the entire bundled React app. Wait until the save spinner finishes before moving on.

### 3d. Update the Manifest (`appsscript.json`) & Verify Drive Service
1. In the left panel, click the **gear icon** (⚙️ **Project Settings**)
2. Check **"Show 'appsscript.json' manifest file in editor"**
3. Go back to the **Editor** (`< >` icon in left panel)
4. Click on **`appsscript.json`**
5. **Replace its entire content** with the downloaded `appsscript.json` and press **`Ctrl+S`** to save
6. Check the **Services** section in the left sidebar — **`Drive`** (`v2`) should now appear automatically.
   - *If `Drive` does not appear under Services*: click **"+"** next to **Services** → choose **Drive API** → Version **`v2`** → **Add**.

---

## Step 4: One-Time Permission Authorization (Important!)

Before deploying the Web App, you **must** authorize the script once inside the Apps Script editor so Google grants access to **Google Sheets**, **Google Drive**, **Gmail/Mail**, and **external market APIs**, and initializes your database and owner email.

1. Make sure **`Code.gs`** is open in the editor (and all files are saved with no unsaved orange dot).
2. In the top toolbar dropdown (next to **Run** / **Debug**, usually showing `doGet` by default), select **`authorizeScriptPermissions`**.
3. Click **Run** (`▶`).
4. A popup **"Authorization required"** will appear → click **"Review permissions"**.
5. **Choose your Google account** (the account that will own and host your financial database).
6. Google will show **"Google hasn't verified this app"**:
   - Click **"Advanced"** (bottom-left link)
   - Click **"Go to Net Worth Manager (unsafe)"**

> [!IMPORTANT]
> **Why does Google say "unsafe"?**
> This warning appears for *every* personal Google Apps Script project because you created it yourself rather than submitting it to Google's public app store review. Only YOUR Google account runs this script and accesses YOUR Drive/Sheets/Gmail. See [SECURITY.md](SECURITY.md) for a plain-language breakdown of every scope.

7. **Grant ALL requested permissions** on the consent screen:
   - Look closely for checkboxes next to permissions (**Google Sheets**, **Google Drive**, **Gmail / Send email**, **External requests**, **View email**).
   - **Make sure you tick "Select all"** (or check every single box) — if any checkbox (especially Drive or Mail) is left unchecked, login OTP emails or document uploads will fail later!
   - Click **"Continue"** / **"Allow"**.
8. Check the **Execution Log** at the bottom of the Apps Script editor. You should see:
   ```
   1. Resolving Owner Email...
   Script executing user: your-email@gmail.com
   2. Checking Spreadsheet access & initializing database...
   Spreadsheet connected: Net Worth Manager Database
   3. Checking Drive access...
   Drive Root Folder: My Drive
   4. Authorizing external HTTP requests (UrlFetchApp)...
   UrlFetchApp test status: 200
   All Apps Script permissions authorized successfully!
   ```
9. *(Optional sanity check)* Change the top toolbar dropdown to **`doHealthCheck`** and click **Run** (`▶`) — verify `"status": "healthy"` appears in the Execution Log.

> [!TIP]
> **What just happened behind the scenes?**
> Running `authorizeScriptPermissions` saved your `OWNER_EMAIL` in Script Properties, created **"Net Worth Manager Database"** in your Google Drive, created all 10 database tabs, and added your email as the **Admin** in the `Team` tab.

---

## Step 5: Deploy as a Web App

1. Click **"Deploy"** → **"New deployment"** (top right)
2. Click the **gear icon** (⚙️) next to "Select type" → choose **"Web app"**
3. Fill in:
   - **Description**: `Initial deployment`
   - **Execute as**: **Me** (`your-email@gmail.com`)
   - **Who has access**: **Anyone** *(don't worry — access is protected by email OTP & your Team sheet; "Anyone" is needed so mobile/PWA/iframe requests reach the app)*
4. Click **"Deploy"**
5. *(If prompted to authorize again, complete the same "Advanced → Allow" prompt.)*
6. **Copy the Web app URL** — this is your personal app URL! It looks like:
   ```
   https://script.google.com/macros/s/AKfycb.../exec
   ```

---

## Step 6: Open & Log In to Your App

1. **Open the deployment URL** in your browser
2. Enter **your Google email address** (the same one you used in Step 4) and click **Continue**
3. Check your Gmail inbox (or Spam folder) for the **6-digit verification code**
4. Enter the code to sign in (grants a 90-day session)
5. 🎉 **You're in!**

---

## What's Next?

### Start Using the App
- **Dashboard**: See your net worth at a glance
- **Assets**: Add your bank accounts, investments, property, gold
- **Spends**: Track daily expenses and transactions
- **Safe**: Store important documents securely in Google Drive
- **Settings**: Configure preferences, add Gemini AI key, tap **Pair Mobile App (QR Code)**, or run **Run Instance Health Check**

<details>
<summary>Preview: Dashboard &amp; Diagnostics inside the app</summary>

<table>
  <tr>
    <td align="center">
      <img src="assets/screenshots/dashboard.png" alt="Net Worth Manager Dashboard" width="240" /><br />
      <b>Net Worth Dashboard</b>
    </td>
    <td align="center">
      <img src="assets/screenshots/mobile-shell-settings.png" alt="Mobile App Diagnostics and Health Check" width="240" /><br />
      <b>Settings &amp; Diagnostics</b>
    </td>
  </tr>
</table>

</details>

### Optional: Add Google Gemini AI
For AI-powered features (natural language transaction entry, CAS PDF parsing, portfolio insights):
1. Go to [aistudio.google.com](https://aistudio.google.com)
2. Click **"Get API Key"** → **"Create API key"**
3. Copy the key
4. In the app, go to **Settings** → **Google Gemini API Key** → paste and save

### Optional: Add More Components
See [FULL-SETUP.md](FULL-SETUP.md) for:
- 🌐 **Firebase Hosting** — Get a nicer URL (e.g., `your-app.web.app`) and lightweight fallback PWA support
- 📱 **Mobile App (Recommended on Mobile)** — Install the Universal Android APK and pair with QR code
- 🔄 **CI/CD** — Automated deployments via GitHub Actions

---

## Verifying Your Setup

After setup, verify everything is working:

| Check | How |
|-------|-----|
| Permissions & DB | Run `doHealthCheck` in Apps Script Editor, or go to **Settings → Run Instance Health Check** inside the app |
| App loads | Open deployment URL — you see the login screen |
| Database created | Check Google Drive for **"Net Worth Manager Database"** spreadsheet |
| Auth works | Complete email OTP verification |
| Sheets access | Add a test asset and verify it appears in the spreadsheet |
| Drive access | Upload a test document to Family Safe |

---

## Updating to a New Version

When a new release is available:
1. Download the new release files
2. Open your Apps Script project at [script.google.com](https://script.google.com)
3. Replace the contents of `Code.gs`, `Drive.gs`, `Index.html`, and `appsscript.json` (save each file)
4. If release notes mention new permissions, run `authorizeScriptPermissions` once in the editor
5. **Deploy → Manage deployments → Edit (✏️) the existing deployment → Version: New version → Deploy**

Your data in Google Sheets is untouched — updates only change the app code.

> See [UPDATING.md](UPDATING.md) for detailed update instructions.
