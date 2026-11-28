<p align="center">
  <img src="https://raw.githubusercontent.com/nozelrosario/net-worth-manager-releases/main/assets/logo.png" alt="Net Worth Manager" width="120" />
</p>

<h1 align="center">Net Worth Manager</h1>

<p align="center">
  <strong>Free, serverless personal finance app — powered by Google Sheets</strong>
</p>

<p align="center">
  Your data. Your Google account. Zero cost. Always available.
</p>

<p align="center">
  <a href="#-features">Features</a> •
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-download">Download</a> •
  <a href="QUICK-START.md">Setup Guide</a> •
  <a href="SECURITY.md">Security</a> •
  <a href="TROUBLESHOOTING.md">Troubleshooting</a>
</p>

---

## 🛡️ What is Net Worth Manager?

Net Worth Manager is a **completely free, self-hosted personal finance application** that runs entirely on Google's free infrastructure. You deploy your own private copy, and all your financial data stays in a Google Sheet in your personal Google Drive — no third-party servers, no subscriptions, no data sharing.

### How It Works

```
┌─────────────────────────────────────────────────────────┐
│                   YOUR GOOGLE ACCOUNT                    │
│                                                          │
│  ┌──────────────┐    ┌──────────────┐    ┌────────────┐ │
│  │ Apps Script   │    │ Google Sheet  │    │ Google     │ │
│  │ (Backend)     │◄──►│ (Database)    │    │ Drive      │ │
│  │ Free compute  │    │ You own this  │    │ (Files)    │ │
│  └──────┬───────┘    └──────────────┘    └────────────┘ │
│         │                                                │
│  ┌──────┴───────┐                                       │
│  │ Firebase      │   ← Optional: nicer URL              │
│  │ Hosting       │                                       │
│  │ (Free tier)   │                                       │
│  └──────────────┘                                       │
└─────────────────────────────────────────────────────────┘
         │
         ▼
   ┌───────────┐
   │ Your      │  Access from any browser or the
   │ Browser / │  mobile app (Android APK)
   │ Phone     │
   └───────────┘
```

### ✨ Features

- **📊 Net Worth Dashboard** — Track all assets (stocks, mutual funds, FDs, gold, real estate, crypto) with live market valuations via Google Finance
- **💰 Expense Tracking** — Log transactions, categorize spending, view trends
- **👨‍👩‍👧‍👦 Family Profiles** — Track ownership across family members with per-member breakdowns
- **📈 Portfolio Analytics** — AI-powered rebalancing suggestions, retirement planning, insurance hub
- **🔒 Family Safe** — Securely store important documents in Google Drive with categorized access
- **📱 SMS Auto-Parsing** — Automatically extract transactions from bank SMS messages
- **📄 CAS Import** — Import mutual fund holdings from CAMS/KFintech Consolidated Account Statements
- **🤖 AI Assistant** — Natural language transaction entry and portfolio insights via Google Gemini (free tier)
- **🌙 Dark Mode** — Full dark/light theme support
- **🔐 Privacy Mode** — One-tap to mask all financial figures
- **📱 Mobile App** — Universal Android APK (recommended for full mobile security & native file handling), with lightweight PWA fallback for iOS/browsers

### 📸 Screenshots

<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/screenshots/dashboard.png" alt="Net Worth Dashboard" width="220" /><br />
      <b>Net Worth Dashboard</b>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/assets-liabilities.png" alt="Assets and Liabilities" width="220" /><br />
      <b>Assets &amp; Liabilities</b>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/cashflow-spends.png" alt="Cashflow and Spends" width="220" /><br />
      <b>Cashflow &amp; Spends</b>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="assets/screenshots/global-macro-cockpit.png" alt="Global Macro Cockpit" width="220" /><br />
      <b>Global Macro Cockpit</b>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/ai-portfolio-advisor.png" alt="AI Portfolio Advisor and CVaR" width="220" /><br />
      <b>AI Advisor &amp; CVaR Stress Test</b>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/family-safe.png" alt="Family Safe Document Vault" width="220" /><br />
      <b>Family Safe (Drive Vault)</b>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="assets/screenshots/portfolio-tools.png" alt="Portfolio Tools and Sync" width="220" /><br />
      <b>Portfolio Sync &amp; Tools</b>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/retirement-hub.png" alt="Retirement and Pension Hub" width="220" /><br />
      <b>Retirement &amp; Pension Hub</b>
    </td>
    <td align="center" width="33%">
      <img src="assets/screenshots/mobile-shell-settings.png" alt="Mobile App Shell and QR Pairing" width="220" /><br />
      <b>Mobile Shell &amp; QR Diagnostics</b>
    </td>
  </tr>
</table>

### 💡 Why It's Free

| Component | Service | Cost |
|-----------|---------|------|
| Backend | Google Apps Script | Free (Google account) |
| Database | Google Sheets | Free (Google account) |
| File Storage | Google Drive | Free (15 GB included) |
| Web Hosting | Firebase Hosting | Free tier (10 GB/month) |
| Market Data | Google Finance | Free (built into Sheets) |
| AI Features | Google Gemini API | Free tier (via AI Studio) |

> **You need nothing more than a Google account to run this app.**

---

## 📥 Download

### Latest Release

> 📱 **[Download Latest APK & Backend Files →](https://github.com/nozelrosario/net-worth-manager-releases/releases/latest)**

Each release includes:
| File | What It Is |
|------|-----------|
| `NetWorthManager-vX.Y.Z.apk` | Android app (Universal — works for everyone) |
| `Code.gs` | Backend code (copy to Apps Script) |
| `Drive.gs` | File management module (copy to Apps Script) |
| `Index.html` | Bundled frontend (copy to Apps Script) |
| `appsscript.json` | Apps Script manifest (copy to Apps Script) |
| `checksums.sha256` | File integrity verification |

---

## 🚀 Quick Start

**Get the core app running in ~15 minutes.** No Firebase, no mobile app, no CI/CD — just the essentials.

👉 **[Full Quick Start Guide →](QUICK-START.md)**

Here's the overview:

### Step 1: Create an Apps Script Project
Go to [script.google.com](https://script.google.com) → New Project → Name it "Net Worth Manager"

### Step 2: Copy the Backend Files
Download the latest release and copy these files into your Apps Script project:
- `Code.gs` → Replace the default `Code.gs`
- `Drive.gs` → Create new file → Paste
- `Index.html` → Create new HTML file → Paste
- `appsscript.json` → Edit manifest (View → Show manifest) → Paste

### Step 3: Authorize Permissions Once (Important!)
In `Code.gs`, select **`authorizeScriptPermissions`** from the top toolbar dropdown → click **Run** (`▶`) → **Review permissions** → **Advanced → Go to Net Worth Manager (unsafe)** → check **Select all** → **Allow**.
This grants Sheets, Drive, Gmail OTP, and external market API permissions and auto-creates your database spreadsheet.

### Step 4: Deploy as Web App
Deploy → New Deployment → Web App → Execute as: **Me** → Access: **Anyone** → Deploy

### Step 5: Open & Enjoy
Click the deployment URL and sign in with your Google email OTP. Run **Settings → Run Instance Health Check** anytime to confirm everything is healthy.

> 📖 **Need more detail?** See the [step-by-step Quick Start guide](QUICK-START.md).

---

## 📱 Mobile App Setup

The **Universal Android APK** is the **recommended** way to use Net Worth Manager on mobile — one download works for everyone and unlocks full **Mobile App Shell** protections (automatic PIN setup prompt, always-on app-switcher Privacy Curtain, persistent session, QR onboarding, 3-layer URL verification, and native Android file upload/viewer integration).

1. Download `NetWorthManager-vX.Y.Z.apk` from the [latest release](https://github.com/nozelrosario/net-worth-manager-releases/releases/latest)
2. Install on your Android device (enable "Install from unknown sources" if prompted)
3. On first launch, enter your Apps Script or Firebase URL — or scan the QR code under **Settings → Mobile App & Diagnostics → Pair Mobile App (QR Code)**
4. Done! The app remembers your URL for future launches.

> ⚠️ **On iOS or can't install APKs?** You can open your Firebase Hosting URL in Safari/Chrome and tap **"Add to Home Screen"** as a **lightweight fallback (PWA)**. Because PWA runs inside the browser sandbox, it lacks automatic PIN onboarding, always-on background Privacy Curtain, QR pairing, persistent app-shell session handling, and native Android file/viewer integration. See the full [APK vs PWA comparison in FULL-SETUP.md](FULL-SETUP.md#apk-vs-pwa-feature-comparison).

---

## 🔐 Security

Your data never leaves your Google account. See **[SECURITY.md](SECURITY.md)** for details on:

- What Google permissions the app needs and why
- How authentication works (email OTP with 90-day sessions)
- Why the "This app isn't verified" warning appears (and why it's safe)
- Mobile app URL validation (domain allowlist + app identity verification)

---

## 📚 Documentation

| Guide | Description |
|-------|-------------|
| **[QUICK-START.md](QUICK-START.md)** | Get running in 15 minutes (Apps Script only) |
| **[FULL-SETUP.md](FULL-SETUP.md)** | Complete setup with Firebase hosting, mobile app |
| **[SECURITY.md](SECURITY.md)** | Security model, permissions, trust |
| **[TROUBLESHOOTING.md](TROUBLESHOOTING.md)** | Common issues and fixes |
| **[UPDATING.md](UPDATING.md)** | How to update to new versions |
| **[docs/architecture.md](docs/architecture.md)** | How the app works under the hood |
| **[docs/optional-components.md](docs/optional-components.md)** | What's optional and what's required |
| **[docs/faq.md](docs/faq.md)** | Frequently asked questions |

---

## 🤝 Getting Help

- **[Issues](https://github.com/nozelrosario/net-worth-manager-releases/issues)** — Report bugs or request features
- **[Discussions](https://github.com/nozelrosario/net-worth-manager-releases/discussions)** — Ask questions, share tips

---

## ⚖️ License

This software is provided for personal, non-commercial use. See [LICENSE](LICENSE) for details.
