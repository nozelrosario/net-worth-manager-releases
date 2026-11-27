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
| 📱 Mobile App (APK) | No | Native Android app with push-to-home-screen feel | ~5 min |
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
2. Copy `config.example.js` to **`config.js`** and replace `YOUR_PROD_DEPLOYMENT_ID` with your Apps Script Web App URL from the Quick Start guide:
   ```javascript
   window.NWM_CONFIG = {
     prod: "https://script.google.com/macros/s/YOUR_PROD_DEPLOYMENT_ID/exec",
     uat: "https://script.google.com/macros/s/YOUR_PROD_DEPLOYMENT_ID/exec"
   };
   ```
3. Copy `.firebaserc.example` to **`.firebaserc`** and replace `YOUR_FIREBASE_PROJECT_ID` / `YOUR_FIREBASE_PROD_SITE_ID` with your Firebase project ID (or let `firebase init hosting` create `.firebaserc`).

> [!TIP]
> Using the official `net-worth-manager-web-portal.zip` bundle automatically includes PWA support (`manifest.json` + service worker), security headers (`firebase.json`), and the `__NWM_IDENTITY__` verification marker used by the Android APK.

#### 4. Deploy to Firebase
```bash
firebase login
firebase init hosting   # Select your Firebase project, use "." as public directory, do NOT overwrite index.html
firebase deploy --only hosting:prod
```

Your app is now available at `https://your-project-id.web.app` 🎉

---

## Mobile App

### Option A: PWA (Recommended — Easiest)

1. Open your app URL (Firebase or Apps Script) in **Chrome on Android**
2. Tap the **three-dot menu** (⋮)
3. Tap **"Add to Home Screen"** or **"Install App"**
4. Done! You now have an app icon on your home screen.

> This works on iOS Safari too: tap the **Share** button → **"Add to Home Screen"**.

### Option B: Android APK (Native App Experience)

1. Download `NetWorthManager-vX.Y.Z.apk` from the [latest release](https://github.com/nozelrosario/net-worth-manager-releases/releases/latest)
2. Transfer to your Android device (or download directly on phone)
3. Open the APK to install
   - If prompted, enable **"Install from unknown sources"** for your browser/file manager
4. Open the app
5. **First launch setup**: Enter your app URL when prompted
   - Your Apps Script URL: `https://script.google.com/macros/s/.../exec`
   - Or your Firebase URL: `https://your-app.web.app`
6. Optionally scan the QR code displayed in your web app's Settings page

> [!NOTE]
> The APK is a **universal build** — it works for everyone. Your personal URL is configured at runtime on first launch, not built into the APK.

#### Verifying APK Integrity
```bash
# Compare the SHA256 hash of your downloaded APK with the published checksum
sha256sum NetWorthManager-vX.Y.Z.apk
# Compare output with the matching line in checksums.sha256
```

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
