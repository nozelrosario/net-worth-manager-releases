# 🔄 Updating to a New Version

This guide explains how to update your Net Worth Manager instance when a new release is published.

---

## Checking for Updates

Visit the [Releases page](https://github.com/nozelrosario/net-worth-manager-releases/releases) to see all available versions. Each release includes a changelog describing what's new.

---

## Update Process

### Step 1: Download the New Release
1. Go to the [latest release](https://github.com/nozelrosario/net-worth-manager-releases/releases/latest)
2. Download: `Code.gs`, `Drive.gs`, `Index.html`, `appsscript.json`
3. Optionally verify checksums:
   ```bash
   sha256sum -c checksums.sha256
   ```

### Step 2: Update Your Apps Script
1. Go to [script.google.com](https://script.google.com) → open your "Net Worth Manager" project
2. For each file (`Code.gs`, `Drive.gs`, `Index.html`, `appsscript.json`):
   - Click on the file in the left panel
   - Select all (Ctrl+A) → Delete
   - Paste the new content from the downloaded file
   - Wait for auto-save (the cloud icon shows "All changes saved")

### Step 3: Re-Authorize (Only If Needed) & Deploy the New Version
1. *(If a release adds new Google permissions or scopes)* Select **`authorizeScriptPermissions`** in `Code.gs` and click **Run** (`▶`) to approve any newly requested permissions.
2. Click **Deploy** → **Manage deployments**
3. Click the **Edit** button (✏️) on your active deployment
4. Under Version, select **"New version"**
5. Click **Deploy**

> [!IMPORTANT]
> You must deploy a **new version** — just pasting new code is not enough. The deployed version is a snapshot; changing source files doesn't update the live deployment until you explicitly deploy a new version.

### Step 4: Verify
Open your app URL and check that it loads correctly. The app automatically reconciles any new database columns on first load.

---

## What About My Data?

**Your data is completely safe during updates.** Updates only replace the app code (`.gs` and `.html` files). Your Google Sheet database is a separate file in your Drive and is never modified by the update process.

| What Changes | What Stays |
|-------------|-----------|
| App code (Code.gs, Drive.gs) | All your financial data |
| Frontend UI (Index.html) | Your session tokens |
| Manifest (appsscript.json) | Your Gemini API key |
| | Your Team / RBAC settings |
| | Your uploaded documents |

---

## Database Schema Migrations

Some updates may add new features that require additional columns or tabs in your spreadsheet. The app handles this automatically:

- **New columns**: Added to existing sheets on first load after update
- **New sheets/tabs**: Created automatically if missing
- **Existing data**: Never modified or deleted by migrations

If you notice issues after an update, run `setupDatabaseSheets` manually:
1. Open your Apps Script project
2. Select `setupDatabaseSheets` from the function dropdown
3. Click **Run** (▶️)

---

## Updating the Mobile App

If a new APK is included in the release:
1. Download the new `NetWorthManager-vX.Y.Z.apk`
2. Install it on your device (it will update over the existing app)
3. Your configured URL is preserved — no need to re-enter it

---

## Rollback

If an update causes issues, you can roll back:
1. Deploy → Manage deployments → Edit (✏️)
2. Under Version, select the **previous version number**
3. Click **Deploy**

This reverts to the exact previous state. You can also re-download old release files from the [releases page](https://github.com/nozelrosario/net-worth-manager-releases/releases).
