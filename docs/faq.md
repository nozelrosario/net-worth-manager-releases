# Frequently Asked Questions

---

### Is this really free?
Yes. The app runs entirely on Google's free tier services (Apps Script, Sheets, Drive, Firebase Hosting). There are no hidden costs, subscriptions, or premium tiers. As long as Google offers these free tiers (which they have for 10+ years), the app is free.

---

### Can anyone see my financial data?
No. Your data is stored in a Google Sheet in YOUR Google Drive. Only people you explicitly share the spreadsheet with can see it. The app developer has zero access to your data.

---

### What happens if this project is abandoned?
Your data remains in your Google Sheet forever — it's just a normal spreadsheet. You can open it, export it, or build on top of it anytime. The app code is in your Apps Script project and continues to work even if the source repository disappears.

---

### Can I share with family members?
Yes. Add family members to the **Team** tab in your Google Sheet. They can be assigned roles: Admin (full access), Editor (can modify data), or Read-Only (view only).

---

### Does the mobile app send data to external servers?
No. The mobile app is a WebView wrapper that loads YOUR deployment URL. All data flows between your phone and your Google account. The app itself doesn't have its own backend or analytics.

---

### Can I use a custom domain instead of `*.web.app`?
Yes. Firebase Hosting supports custom domains. Set it up in the Firebase Console under Hosting → Custom domains. The mobile app supports custom domains via the advanced setup option.

---

### How much data can I store?
- **Google Sheets**: Up to 10 million cells per spreadsheet (more than enough for decades of transactions)
- **Google Drive**: 15 GB free storage (for documents in Family Safe)
- **Apps Script**: 90 minutes of daily compute time (more than enough for personal use)

---

### Can I export my data?
Yes. Open "Net Worth Manager Database" in Google Drive and download it as Excel (.xlsx), CSV, or PDF. Your data is never locked in — it's always a plain spreadsheet.

---

### What browsers are supported?
Any modern browser: Chrome, Firefox, Safari, Edge. The app is responsive and works on both desktop and mobile browsers.

---

### How do I delete my instance?
1. Delete the Apps Script project at [script.google.com](https://script.google.com)
2. Delete "Net Worth Manager Database" from Google Drive
3. Delete the "Net Worth Manager" folder from Google Drive (Family Safe files)
4. Optionally: delete the Firebase project, uninstall the APK

That's it. No accounts to cancel, no emails to send.

---

### Can I use this without Google?
No. The app is built on Google's ecosystem (Apps Script, Sheets, Drive). This is what makes it free and self-contained, but it does require a Google account.

---

### Is the mobile app available for iOS?
Currently, only the **Universal Android APK** (our recommended mobile option) is provided. On iOS or devices where APK installation isn't possible, you can use **PWA ("Add to Home Screen")** in Safari as a **lightweight fallback** (best with Firebase Hosting). Note that PWA runs in the browser sandbox and lacks Mobile App Shell features such as automatic PIN onboarding, an always-on background Privacy Curtain, persistent native session/URL storage, QR code pairing, and native Android file chooser/viewer handling — see [APK vs PWA Comparison](../FULL-SETUP.md#apk-vs-pwa-feature-comparison).
