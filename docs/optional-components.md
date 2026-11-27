# Optional Components

Net Worth Manager is modular — only the Apps Script backend is required. Everything else is optional and can be added anytime.

---

## Required vs Optional

| Component | Required? | What You Get Without It | What It Adds |
|-----------|----------|------------------------|-------------|
| **Apps Script Backend** | ✅ **Required** | — | The core app: dashboard, assets, spending, safe, AI |
| **Firebase Hosting** | ❌ Optional | Use the long `script.google.com/macros/s/.../exec` URL directly | Shorter URL like `your-app.web.app` |
| **Mobile App (APK)** | ❌ Optional (**Recommended on Mobile**) | Use the web app in a browser or lightweight PWA fallback (no auto-PIN onboarding, always-on Privacy Curtain, QR pairing, or native Android file/viewer shell) | Dedicated Mobile App Shell security, QR setup, persistent session, native upload chooser & document viewer |
| **UAT Environment** | ❌ Optional | Test changes directly on your production instance | Safe testing environment before changes go live |
| **CI/CD (GitHub Actions)** | ❌ Optional | Update by manually pasting code in Apps Script editor | Auto-deploy when you push to GitHub |
| **Gemini AI** | ❌ Optional | Manual transaction entry and standard analytics | Natural language input, AI portfolio insights |

---

## Decision Guide

### "I just want to track my finances"
→ **Apps Script only** (Quick Start guide, 15 minutes)

### "I want a nicer URL and mobile app"
→ **Apps Script + Firebase + APK** (Full Setup guide, 30 minutes)

### "I want automated deployments and a dev workflow"
→ **Everything** (Full Setup guide + CI/CD section, 1 hour)

---

## Component Dependencies

```
Apps Script Backend (required)
├── Firebase Hosting (optional, needs Apps Script URL)
│   └── Mobile App (optional, needs Firebase or Apps Script URL)
├── Gemini AI (optional, just needs an API key)
└── CI/CD (optional, needs GitHub + clasp)
```

No optional component depends on another optional component. You can add Firebase without CI/CD, or use the mobile app without Firebase (just point it at your Apps Script URL).
