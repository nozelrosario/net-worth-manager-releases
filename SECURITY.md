# 🔐 Security Model

Net Worth Manager is designed with a **"you own everything"** security model. This document explains what data the app accesses, how authentication works, and why certain permissions are needed.

---

## Core Principle: Your Data Stays in Your Account

```
┌───────────────────────────────────────────────┐
│            YOUR GOOGLE ACCOUNT                 │
│                                                │
│  Apps Script (runs your code)                  │
│       │                                        │
│       ├──► Google Sheet (your financial data)   │
│       ├──► Google Drive (your documents)        │
│       └──► Gmail (sends OTP to you)             │
│                                                │
│  NO external servers. NO third-party databases. │
│  NO data leaves your account.                   │
└───────────────────────────────────────────────┘
```

**There is no central server.** Each user has their own completely independent instance. The developer has zero access to your data.

---

## Google Permissions Explained

When you first deploy the app, Google asks you to authorize several permissions. Here's exactly what each one does and why it's needed:

| Permission | Why It's Needed | What It Can Access |
|-----------|----------------|-------------------|
| **Google Sheets** (`spreadsheets`) | The app uses a Google Sheet as its database to store your assets, transactions, and settings | All spreadsheets in your account (but the app only reads/writes its own "Net Worth Manager Database" sheet) |
| **Google Drive** (`drive`) | Storing uploaded documents in the Family Safe feature; reading CAS statements and SMS backup files | Files and folders in your Drive (but the app only accesses its own "Net Worth Manager" folder) |
| **Email** (`userinfo.email`) | Identifying who you are for login | Your email address only |
| **Send Email** (`mail.google.com`, `script.send_mail`) | Sending you the OTP verification code when you log in | Can send emails as you (but only sends the OTP code) |
| **External Requests** (`script.external_request`) | Fetching live mutual fund NAVs from AMFI, AI insights from Gemini API | Can make HTTP requests to external services |

> [!IMPORTANT]
> **Why broad permissions?** Google Apps Script doesn't support fine-grained scopes like `drive.file` (access only files the app created). The app requests standard scopes, but the code only accesses its own data. Since you can inspect the code yourself, you can verify this.

---

## "This App Isn't Verified" Warning

When you authorize the app for the first time, you'll see this:

> ⚠️ **Google hasn't verified this app**
> The app is requesting access to sensitive info in your Google Account.

**This is normal and safe.** Here's why:

1. This warning appears for ALL personal Apps Script projects — it's not a sign of anything wrong
2. **You deployed this code yourself** to your own Google account
3. The script runs under YOUR account with YOUR data only
4. Google only verifies apps that are published to the public — personal scripts aren't published
5. To proceed: Click **"Advanced"** → **"Go to Net Worth Manager (unsafe)"**

> [!NOTE]
> The word "unsafe" is misleading. It just means Google hasn't reviewed the code — which makes sense because it's YOUR personal script, not a public app.

---

## Authentication: How Login Works

Net Worth Manager uses **email OTP (One-Time Password)** authentication:

1. You enter your email address
2. The app sends a 6-digit code to that email via Gmail
3. You enter the code to verify
4. A **90-day session token** is created and stored server-side in a hidden `_Sessions` tab in your Google Sheet
5. You stay logged in for 90 days

### Why Not Google Sign-In (OAuth)?
Since the app runs as an Apps Script web app, it uses `Session.getActiveUser()` for user identification. The email OTP provides an additional verification layer with long-lived sessions, so you don't need to re-authenticate frequently.

### Session Security
- Tokens are random UUIDs, not guessable
- Stored server-side only (in the hidden `_Sessions` sheet)
- Auto-expire after 90 days
- Expired sessions are automatically cleaned up

---

## Mobile App URL Security

The Android APK validates the URL you enter on first launch through three layers:

### Layer 1: Domain Allowlist
Only URLs on these Google-controlled domains are accepted:
- `*.web.app` (Firebase Hosting)
- `*.firebaseapp.com` (Firebase Hosting legacy)
- `script.google.com/macros/s/*/exec` (Apps Script)

**HTTPS is enforced** — HTTP URLs are rejected.

### Layer 2: App Identity Verification
After loading, the app verifies the page is a genuine Net Worth Manager instance by checking for a cryptographic identity marker (`window.__NWM_IDENTITY__`).

### Layer 3: Navigation Guard
During your session, the WebView only allows navigation to:
- Your configured app URL
- `accounts.google.com` (for Google auth flows)
- `script.google.com` (for backend calls)

All other URLs are blocked, preventing redirect-based attacks.

---

## Role-Based Access Control (RBAC)

If you share the app with family members:

| Role | Can View | Can Edit | Can Manage Team |
|------|---------|---------|----------------|
| **Admin** (Owner) | ✅ | ✅ | ✅ |
| **Editor** (Default) | ✅ | ✅ | ❌ |
| **Read-Only** | ✅ | ❌ | ❌ |

- The deploying user is automatically the **Admin**
- Add family members via the **Team** tab in the Google Sheet
- Role-based access is enforced server-side — read-only users cannot modify data even if they try

---

## Mobile App Security Features

| Feature | Description |
|---------|-------------|
| **PIN Lock** | 4-digit PIN with SHA-256 hashing (auto-prompted after OTP login in the Android APK; manual opt-in in browser/PWA) |
| **Privacy Curtain** | Always auto-masks the screen on app switch/background in the Android APK; only active with PIN/idle timeout in browser/PWA |
| **Auto-Lock / Inactivity Timeout** | App-lifecycle grace periods (`Immediate` / `1m` / `5m` / `15m`) in the Android APK; browser idle lockout (`5m` / `15m` / `30m`) in web/PWA |
| **Privacy Mode** | One-tap toggle to mask all financial figures with `₹ ••••••` |

---

## Data Backup & Export

Your data is always accessible as a regular Google Sheet:
1. Open Google Drive
2. Find "Net Worth Manager Database"
3. Open it — all your data is in organized tabs
4. Download as Excel, CSV, or PDF anytime

**You can never be locked out of your own data.**

---

## Third-Party Services

The app connects to these external services (all optional or for read-only data):

| Service | Purpose | Data Sent |
|---------|---------|-----------|
| AMFI India (`amfiindia.com`) | Live mutual fund NAV data | Nothing — read-only download |
| MFAPI (`api.mfapi.in`) | Mutual fund search and history | Search queries only |
| Google Gemini API | AI features (if configured) | Transaction text, portfolio summary (for AI processing) |
| Yahoo Finance | Gold price fallback | Nothing — read-only |

> [!NOTE]
> Gemini API sends anonymized data for processing. If you're concerned about this, don't add a Gemini API key — the app works fully without AI features.

---

## Verifying Release Integrity

Each release includes a `checksums.sha256` file. Verify downloaded files:

```bash
# Download the checksums file and the release artifacts
sha256sum -c checksums.sha256
```

This ensures the files haven't been tampered with since they were published.
