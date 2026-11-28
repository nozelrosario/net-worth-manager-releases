# 🏗️ Full Setup Guide

**Complete setup for all components** — Apps Script backend, Firebase hosting, mobile app, and optional CI/CD.

> [!IMPORTANT]
> Complete the **[Quick Start Guide](QUICK-START.md)** first. This guide builds on top of it with optional components.

---

## Table of Contents

1. [Component Overview](#component-overview)
2. [Firebase Hosting (Optional)](#firebase-hosting)
3. [Mobile App (Optional)](#mobile-app)
4. [CI/CD with GitHub Actions (Optional — Advanced)](#cicd-with-github-actions)
5. [Gemini AI Setup](#gemini-ai-setup)

---

## Component Overview

| Component | Required? | What It Adds | Setup Time |
|-----------|----------|-------------|-----------|
| ✅ Apps Script Backend | **Yes** | The core app — already done in Quick Start | Done ✅ |
| 🌐 Firebase Hosting | No | Nicer URL (`your-app.web.app`) instead of long `script.google.com/...` URL | ~10 min |
| 📱 Mobile App (APK) | No (**Recommended on Mobile**) | Full Android wrapper (auto-PIN prompt, Privacy Curtain, QR setup, native file/viewer integration) | ~5 min |
| 🔄 CI/CD | No | Auto-deploy when you update code (requires GitHub fork) | ~20 min |
| 🤖 Gemini AI | No | Natural language input, AI portfolio insights | ~2 min |

> [!TIP]
> You can stop at any section. Each component is independent — you don't need Firebase to use the mobile app, and you don't need CI/CD for anything to work.

---

## Firebase Hosting

Firebase Hosting gives you a **cleaner, shorter URL** for your app. Instead of a long `script.google.com/macros/s/...` URL, you get something like `https://my-finance-app.web.app`.

### What Firebase Hosting Does
It hosts a simple HTML wrapper page that loads your Apps Script web app in an iframe. The actual app logic still runs in Apps Script.

### Setup Steps

#### 1. Create a Firebase Project
1. Go to [console.firebase.google.com](https://console.firebase.google.com)
2. Click **"Add project"**
3. Enter a project name (e.g., `my-net-worth-manager`)
4. Disable Google Analytics (not needed) → **Create project**

#### 2. Set Up Firebase Hosting
1. In the Firebase console, go to **Build** → **Hosting**
2. Click **"Get started"**
3. Install Firebase CLI (if not already):
   ```bash
   npm install -g firebase-tools
   ```
4. Login to Firebase:
   ```bash
   firebase login
   ```

#### 3. Download & Configure the Portal Bundle
1. Download **`net-worth-manager-web-portal.zip`** from the **[Latest Release](https://github.com/nozelrosario/net-worth-manager-releases/releases/latest)** and extract it into a folder on your computer.
2. Copy `config.example.js` to **`config.js`** and replace `YOUR_DEPLOYMENT_ID` with your Apps Script Web App URL from the Quick Start guide:
   ```javascript
   window.NWM_CONFIG = {
     url: "https://script.google.com/macros/s/YOUR_DEPLOYMENT_ID/exec"
   };
   ```
3. *(Optional)* Copy `.firebaserc.example` to **`.firebaserc`** and set your Firebase project ID (or let `firebase init hosting` create `.firebaserc` for you).

> [!TIP]
> Using the official `net-worth-manager-web-portal.zip` bundle automatically includes the `__NWM_IDENTITY__` verification marker used by the Android APK, security headers (`firebase.json`), and fallback PWA support (`manifest.json` + service worker) for iOS or desktop browsers.

#### 4. Deploy to Firebase
```bash
firebase login
firebase init hosting   # Select your Firebase project, use "." as public directory, do NOT overwrite index.html
firebase deploy
```

Your app is now available at `https://your-project-id.web.app` 🎉

---

## Mobile App

### Option A: Android APK (Recommended)

The **Universal Android APK** runs Net Worth Manager inside a dedicated **Mobile App Shell** with full security lifecycle integration, QR onboarding, and native Android file handling.

1. Download `NetWorthManager-vX.Y.Z.apk` from the [latest release](https://github.com/nozelrosario/net-worth-manager-releases/releases/latest)
2. Transfer to your Android device (or download directly on your phone)
3. Open the APK to install
   - If prompted, enable **"Install from unknown sources"** for your browser or file manager
4. Open the app
5. **First launch setup**: Pair your personal instance in seconds:
   - Scan the QR code from your web app under **Settings → Mobile App & Diagnostics → Pair Mobile App (QR Code)**, **or**
   - Paste your URL manually (`https://your-app.web.app` for Firebase Hosting, or `https://script.google.com/macros/s/.../exec` for Apps Script)

<details>
<summary>Preview: Mobile Shell status, QR pairing, and Instance Health Check in Settings</summary>

<p align="center">
  <img src="assets/screenshots/mobile-shell-settings.png" alt="Mobile App Shell and Diagnostics in Settings" width="260" />
</p>

</details>

> [!NOTE]
> The APK is a **universal build** — it works for everyone. Your personal URL is configured at runtime on first launch, not compiled into the APK.

#### Verifying APK Integrity
```bash
# Compare the SHA256 hash of your downloaded APK with the published checksum
sha256sum NetWorthManager-vX.Y.Z.apk
# Compare output with the matching line in checksums.sha256
```

### Option B: PWA / Browser App (Lightweight Fallback)

Use **PWA ("Add to Home Screen")** only as a fallback when Android APK installation isn't an option — such as on **iOS (Safari)**, desktop browsers, or managed devices that restrict APK sideloading.

1. Open your **Firebase Hosting URL** (`https://your-app.web.app`) in **Chrome on Android** or **Safari on iOS**
   - *Note*: True PWA install (`manifest.json` + service worker) requires Firebase Hosting. Using "Add to Home Screen" on a raw `script.google.com` URL creates a plain browser shortcut instead.
2. In Android Chrome: tap **⋮** → **"Install App"** / **"Add to Home Screen"**. In iOS Safari: tap **Share** → **"Add to Home Screen"**.

> [!WARNING]
> **PWA Limitations**: PWA mode runs as a standard **Web Browser Session** inside the browser sandbox rather than the **Mobile App Shell**. Several security and Android integration features are unavailable or reduced in PWA mode (see comparison below).

### APK vs PWA Feature Comparison

| Capability | Android APK (Recommended) | PWA / Browser Fallback |
|---|---|---|
| **Runtime Environment** | Dedicated `Mobile App Shell` container (`AsyncStorage` URL persistence) | `Web Browser Session` sandbox (subject to browser tab/storage policies) |
| **OTP Session Persistence** | Persistent app-shell session until sign-out (90-day backend token) | Ephemeral tab storage by default (must manually enable **Keep Me Signed In**; standalone iOS PWAs may still evict web storage) |
| **PIN Lock Onboarding** | Automatically prompts to set a 4-digit SHA-256 PIN after fresh OTP login | No automatic PIN prompt (must be enabled manually in Security settings) |
| **Auto-Lock Behavior** | Native app-lifecycle **Auto-Lock Grace Period** (`Immediate`, `1 min`, `5 min`, `15 min`) | Browser **Inactivity Lockout** idle timer (`5 min`, `15 min`, `30 min`) + tab visibility events |
| **Background Privacy Curtain** | **Always masks** financial data when switching apps or backgrounding — even without a PIN | Only masks on backgrounding if PIN Lock is manually enabled (or when browser idle timeout triggers) |
| **Family Safe Upload & Native Viewer** | Direct integration with Android's native file chooser & camera capture; **Open in Native Viewer** cleanly opens Drive files in Android's native viewer/browser | Runs inside nested cross-origin iframes (when on Firebase); mobile browsers / standalone iOS PWAs can restrict camera/multi-file pickers and `target="_blank"` viewer popups |
| **QR Pairing & Anti-Phishing** | Camera QR pairing (`nwm://`), 3-layer domain allowlist, `__NWM_IDENTITY__` verification, and strict navigation guard | Manual URL typing/bookmarking only; relies on browser address bar |
| **Hardware Back Navigation & Offline UI** | Android Back button navigates modals and history; dedicated offline retry & URL reset screen | Standard browser/PWA navigation only |

> [!NOTE]
> Neither the Android APK nor PWA reads device SMS messages in the background or registers as an Android system Share-Sheet target — SMS import works through Google Drive XML upload/scanning inside the app.

---

## CI/CD with GitHub Actions

> [!WARNING]
> This section is for **advanced users** who want automated deployments. It requires a GitHub account, familiarity with git, and the `clasp` CLI tool. Most users can skip this entirely and update manually (see [UPDATING.md](UPDATING.md)).

### Why CI/CD?
Automated deployments mean you can update your app by simply pushing code to GitHub, instead of manually copying files in the Apps Script editor.

### Prerequisites
- A GitHub account
- Git installed locally
- Node.js installed
- `@google/clasp` installed: `npm install -g @google/clasp`

### Setup Steps

#### 1. Fork or Create a Private Repo
Create a private GitHub repository for your personal deployment.

#### 2. Set Up clasp
```bash
clasp login
# This creates ~/.clasprc.json with your credentials
```

#### 3. Connect to Your Apps Script Project
```bash
clasp clone YOUR_SCRIPT_ID
```

#### 4. Configure GitHub Secrets
In your GitHub repo, go to Settings → Secrets → Actions, and add:

| Secret | Value | How to Get It |
|--------|-------|--------------|
| `CLASPRC_JSON` | Contents of `~/.clasprc.json` | `cat ~/.clasprc.json` |
| `SCRIPT_ID` | Your Apps Script project ID | Apps Script → Project Settings → Script ID |
| `DEPLOYMENT_ID` | Your web app deployment ID | Apps Script → Deploy → Manage deployments → Copy ID |

#### 5. Add the Deployment Workflow
Create `.github/workflows/deploy.yml` in your repo — see [scripts/deploy-workflow.yml](scripts/deploy-workflow.yml) for a template.

---

## Gemini AI Setup

The app supports Google Gemini AI for natural language transaction entry and intelligent portfolio insights. This uses Google's free tier.

### Get a Free API Key
1. Go to [aistudio.google.com](https://aistudio.google.com)
2. Sign in with your Google account
3. Click **"Get API Key"** in the left sidebar
4. Click **"Create API key in new project"** (or select an existing project)
5. Copy the generated key

### Configure in the App
1. Open your Net Worth Manager app
2. Go to **Settings** (gear icon)
3. Tap **"Gemini API Key"**
4. Paste your API key and save

> [!NOTE]
> The API key is stored securely in your Apps Script's server-side properties. It is not visible to anyone accessing your web app.

### Free Tier Limits
- 60 requests per minute
- 1,500 requests per day
- More than enough for personal use

---

## What's Next?

- **[SECURITY.md](SECURITY.md)** — Understand the security model
- **[TROUBLESHOOTING.md](TROUBLESHOOTING.md)** — Fix common issues
- **[UPDATING.md](UPDATING.md)** — Keep your app up to date
