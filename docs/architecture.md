# Architecture Overview

How Net Worth Manager works under the hood.

---

## System Layers

```
┌─────────────────────────────────────────────────────────────────┐
│  Mobile App (Expo/React Native)                                  │
│  Just a WebView wrapper — loads the Firebase URL                 │
│  With runtime URL config + 3-layer security validation           │
├─────────────────────────────────────────────────────────────────┤
│  Web Portal (Firebase Hosting)                                   │
│  Static HTML page that iframes the Apps Script Web App           │
│  Provides a nicer URL (*.web.app) — completely optional          │
├─────────────────────────────────────────────────────────────────┤
│  Frontend (React + Vite + Tailwind CSS)                          │
│  Bundled into a single Index.html via vite-plugin-singlefile     │
│  Served by Apps Script's HtmlService                             │
├─────────────────────────────────────────────────────────────────┤
│  Backend (Google Apps Script)                                    │
│  Code.gs — API engine, auth, CRUD, market sync, AI              │
│  Drive.gs — File uploads, CAS parsing, SMS backup                │
│  Runs serverless on Google's infrastructure                      │
├─────────────────────────────────────────────────────────────────┤
│  Data Layer (Google Sheets + Google Drive)                        │
│  Sheet tabs = database tables (Assets, Transactions, etc.)       │
│  Drive folders = document storage (Family Safe, CAS imports)     │
│  GOOGLEFINANCE() formulas = live market data                     │
└─────────────────────────────────────────────────────────────────┘
```

## Why Google Apps Script?

Apps Script is a unique platform that provides:
- **Zero-cost compute**: Your code runs on Google's servers for free
- **Built-in auth**: `Session.getActiveUser()` identifies users without OAuth setup
- **Native Google API access**: Direct access to Sheets, Drive, Gmail without API keys
- **Web app hosting**: Serves HTML to browsers without a separate hosting provider
- **No infrastructure**: No servers to manage, no databases to provision, no scaling to worry about

The tradeoff is performance (Apps Script is slower than dedicated servers) and the single-file HTML constraint (which is why the React app is bundled with `vite-plugin-singlefile`).

## Data Flow

```
User Action (e.g., "Add Asset")
       │
       ▼
React Frontend (in browser)
       │ window.google.script.run.addRecord(...)
       ▼
Apps Script Backend (Code.gs)
       │ SpreadsheetApp.openById(id).getSheetByName('Assets')
       ▼
Google Sheet (your database)
       │ Row inserted with asset data
       ▼
Response returned to frontend → UI updates
```

## Database Schema

The Google Sheet serves as a relational database with these tabs:

| Tab | Purpose | Key Columns |
|-----|---------|-------------|
| `Assets` | All financial assets | Asset ID, Type, Name, Category, Owner, Cost, Current Value, Details JSON |
| `Transactions` | Income/expense records | Txn ID, Date, Type, Amount, Category, Merchant |
| `Team` | RBAC user management | Member Name, Emails, Role |
| `Settings` | App configuration | Key-value pairs |
| `FamilyProfiles` | Family member profiles | Name, Relation, Ownership % |
| `Events` | Financial events/reminders | Date, Type, Title, Amount |
| `Safe` | Document metadata | Name, Category, Files JSON |
| `MarketQuotes` | Live market data | Symbol, Live Price (GOOGLEFINANCE formulas) |
| `Audit` | Action log | Timestamp, Action, User, Details |
| `_Sessions` | Auth tokens (hidden) | Token, Email, Expiry |

Complex objects are stored as stringified JSON in a `Details JSON` column, keeping the schema flexible without excessive columns.
