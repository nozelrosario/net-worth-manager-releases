# 🔧 Troubleshooting

Common issues and their solutions when setting up or using Net Worth Manager.

---

## Setup Issues

### "Google hasn't verified this app"

**When**: First time authorizing the Apps Script deployment.

**Solution**: This is expected for all personal Apps Script projects.
1. Click **"Advanced"** (bottom left)
2. Click **"Go to Net Worth Manager (unsafe)"**
3. Review permissions → Click **"Allow"**

See [SECURITY.md](SECURITY.md) for why this warning appears.

---

### "Authorization required" or "One-Time Mail Permission Required"

**When**: After deploying, the app shows an authorization prompt, fails to send OTP emails, or fails on Drive/external requests.

**Solution**:
1. Open your project at [script.google.com](https://script.google.com) → open `Code.gs`
2. In the top toolbar function dropdown, select **`authorizeScriptPermissions`**
3. Click **Run** (`▶`) → **Review permissions** → choose your Google account
4. Click **Advanced** → **Go to Net Worth Manager (unsafe)**
5. **Important**: Check **"Select all"** (ensure Sheets, Drive, Gmail/Send email, and External requests checkboxes are ALL ticked) → click **Continue** / **Allow**
6. If a permission checkbox was previously skipped and Google no longer asks:
   - Go to [myaccount.google.com/permissions](https://myaccount.google.com/permissions)
   - Remove access for **Net Worth Manager**
   - Return to Apps Script and re-run **`authorizeScriptPermissions`** selecting **all** permissions

---

### `ReferenceError: Drive is not defined` or Drive API errors

**When**: Uploading documents in Family Safe or scanning CAS/SMS folders fails with a Drive service error.

**Solution**:
1. Verify `appsscript.json` matches the downloaded release file (`"serviceId": "drive"`, `"version": "v2"` under `enabledAdvancedServices`)
2. In the Apps Script Editor left sidebar under **Services**, confirm **Drive** (`v2`) is listed. If not, click **Services (+)** → select **Drive API** → Version **`v2`** → **Add**
3. Re-run **`authorizeScriptPermissions`** and deploy a **New version**

---

### How to run a full diagnostic check

If something isn't working and you want to pinpoint which service is failing:
- **In the Apps Script Editor**: Select **`doHealthCheck`** from the top dropdown → click **Run** (`▶`) → inspect the Execution Log for `owner`, `database`, `drive`, `mail`, `gemini`, and `webApp`.
- **Inside the Web App** (once signed in as Admin): Go to **Settings → Mobile App & Diagnostics → Run Instance Health Check**.

---

### "TypeError: Cannot read properties of null" or blank screen

**When**: App loads but shows errors or nothing.

**Possible causes**:
1. **Files not copied correctly** — Re-open your Apps Script project and verify all 4 files exist: `Code.gs`, `Drive.gs`, `Index.html`, `appsscript.json`
2. **Manifest not updated** — Check that "Show manifest file in editor" is enabled in Project Settings and that `appsscript.json` has the correct content
3. **Old deployment** — If you made changes after deploying, you need to create a **New Version**: Deploy → Manage deployments → Edit → Version: "New version" → Deploy

---

### "The script completed but the returned value is not a supported return type"

**When**: Trying to access the web app URL.

**Solution**: Make sure you deployed as a **Web App**, not a Library or API Executable:
1. Deploy → New deployment
2. Select type: **Web app** (gear icon)
3. Execute as: **Me**
4. Access: **Anyone**

---

### Database spreadsheet not created

**When**: You open the app but no "Net Worth Manager Database" appears in Google Drive.

**Solution**:
1. Open your Apps Script project
2. In the editor, run the function `setupDatabaseSheets` manually:
   - Select `setupDatabaseSheets` from the function dropdown (top bar)
   - Click **Run** (▶️)
   - Authorize if prompted
3. Check your Google Drive — the spreadsheet should now exist

---

## App Usage Issues

### OTP email not arriving

**Possible causes**:
1. **Check spam/junk folder** — The OTP email may be filtered
2. **Email delay** — Wait up to 2 minutes; Gmail may delay script-sent emails
3. **Daily email quota** — Apps Script has a limit of 100 emails/day. If you've sent many OTPs, wait 24 hours
4. **Incorrect email** — Verify the email address you entered matches your Google account

---

### "Session expired" / asked to re-verify frequently

**When**: You're asked to verify your email again before 90 days.

**Possible causes**:
1. **Cleared browser data** — Session tokens are stored in your browser. Clearing cookies/data removes them
2. **Different browser/device** — Each browser/device needs its own session
3. **Private/incognito mode** — Sessions don't persist in private browsing

---

### App loads but data doesn't appear

**Possible causes**:
1. **Spreadsheet deleted or moved** — Check if "Net Worth Manager Database" is in your Drive (including Trash)
2. **Script property lost** — If the spreadsheet ID was lost:
   - Open Apps Script → Project Settings → Script Properties
   - Check if `SPREADSHEET_ID` exists and points to the correct spreadsheet
   - If missing, delete the property and the app will create a new database on next load
3. **Multiple Google accounts** — If you're signed into multiple accounts, make sure Apps Script is running under the correct one

---

### Market prices not updating

**When**: Live prices for stocks/gold/indices show stale values.

**Possible causes**:
1. **Google Finance quota** — `=GOOGLEFINANCE()` formulas have rate limits. Wait and refresh
2. **Mutual fund NAV** — AMFI data updates once daily (after market close, ~11:30 PM IST)
3. **Weekend/holidays** — Market data doesn't update on non-trading days

---

### File upload fails in Family Safe

**Possible causes**:
1. **File too large** — Apps Script has a 50MB file size limit for blob operations
2. **Drive storage full** — Check your Google Drive storage
3. **Missing Drive permission** — Re-authorize the app (the `drive` scope is needed)

---

## Mobile App Issues

### "URL not allowed" when entering my app URL

**Solution**: The mobile app only accepts URLs on these domains:
- `*.web.app` (Firebase)
- `*.firebaseapp.com` (Firebase)
- `script.google.com/macros/s/*/exec` (Apps Script)

Make sure you're entering the **complete** URL including `https://`.

---

### App shows "Unverified Instance" warning

**When**: After entering your URL, the app shows a warning.

**Possible causes**:
1. **Outdated backend** — Your deployed backend may be an older version that doesn't include the identity marker. Update to the latest release
2. **Custom wrapper** — If you've modified the frontend HTML, make sure the `__NWM_IDENTITY__` marker is present

---

### App lost my URL / asking to set up again

**When**: The app asks for your URL again after already setting it up.

**Possible causes**:
1. **App data cleared** — If you cleared the app's data/cache in Android settings, the saved URL is lost. Re-enter it
2. **App reinstalled** — Reinstalling resets all saved data. Re-enter your URL

---

## Update Issues

### App breaks after updating Code.gs

**Possible causes**:
1. **Didn't create new version** — After pasting new code, you must deploy a new version:
   - Deploy → Manage deployments → Edit (✏️) → Version: **New version** → Deploy
2. **Partial update** — Make sure you updated ALL files (Code.gs, Drive.gs, Index.html, appsscript.json), not just one
3. **Schema migration needed** — Some updates add new columns to the spreadsheet. The app auto-adds missing columns on first load, but if issues persist, run `setupDatabaseSheets` manually from the Apps Script editor

---

## Getting More Help

If your issue isn't listed here:
1. Check the [Issues](https://github.com/nozelrosario/net-worth-manager-releases/issues) page — someone may have reported the same problem
2. [Open a new issue](https://github.com/nozelrosario/net-worth-manager-releases/issues/new) with:
   - What you were trying to do
   - What happened instead
   - Any error messages (screenshot if possible)
   - Your browser and device info
