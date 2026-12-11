# Khata
Track finances, log daily spends, manage category accounts (khatas), and save money — stored locally in your browser.

# Khata

A digital khata ledger and personal finance tracker built for logging daily transactions, managing category accounts, tracking budgets, and hitting savings goals.

**Live App:** [khata1-eight.vercel.app](https://khata1-eight.vercel.app)

---

## Why Khata

Most expense trackers require accounts, sync bank data to third-party servers, or clutter basic logging behind subscriptions. Khata treats personal money management like an actual ledger book (**Bahi-Khata**): every rupee is dated, categorized into accounts (*Khatas*), and stored directly on your own device.

---

## Features

### Daily Allowance & Transaction Logs
- **Safe-to-Spend Today:** Automatically calculates your daily spending limit from your remaining cycle budget and days left in the month.
- **Natural-Language & Voice Input:** Type or speak expenses naturally (e.g., *"went to the movies for 250 rupees"* or *"metro 60"*). Automatically extracts amounts, items, categories, and dates.
- **Essential Spends:** Mark fixed monthly necessities (like a metro pass or rent) as *Essential* so they count against your overall ledger without distorting your daily safe-to-spend limit.
- **Mid-Cycle Top-Ups & Inflow History:** Add extra money received mid-month using a quick drag slider (`₹0–₹2,500`) or custom amount, with full inflow tracking.
- <img width="1512" height="838" alt="Screenshot 2026-12-11 at 11 06 02 AM" src="https://github.com/user-attachments/assets/2d24738a-ae6f-469d-b0c7-458473defcd5" />
<img width="1512" height="824" alt="Screenshot 2026-12-11 at 11 07 57 AM" src="https://github.com/user-attachments/assets/c8a3deee-a587-4c8e-8a98-06e6ce2f4bb8" />



### Category Accounts (Khatas)
- Track spending across built-in accounts (*Food, Travel, College, Entertainment, Social, Shopping, Gaming, Subscriptions*) or create custom **Khatas** with your own colors, Need/Want classification, and auto-matching keywords.
- **Auto-Split Suggestions:** One-tap monthly budget allocation across active accounts, with real-time buffer tracking.

### Insights & Savings Goals
- **Savings Goal Tracker:** Set a target item/amount, record deposits or withdrawals, and get live daily/weekly pace calculations that update on every addition.
- **Dynamic Impulse Score:** Tracks Need vs. Want ratios based on the exact number of days you've logged, switching to a 7-day rolling comparison once you pass a week.
- **Smart Tips & Top Wants:** Highlights your biggest want categories and data-backed ways to stay under budget.

### Calendar, Archives & Data Ownership
- **Spending Calendar:** Monthly heatmap view with a slide-up ledger per date to inspect, edit, or log missed past transactions.
- **My Spends & Monthly Rollover:** Automatically archives closed cycles and generates end-of-month summaries while letting you browse historical months.
- **100% Local-First & Private:** All records live in browser `localStorage` with persistent storage enabled—zero servers, zero sign-ups, zero tracking of financial records.
- **JSON Backup & Restore:** Export a complete snapshot (transactions, custom khatas, goals, budgets, archives, and theme) and seamlessly restore or merge anytime.

### Desktop Web + Standalone Phone App (PWA)
- Automatically adapts between a two-column desktop sidebar layout and a mobile bottom-tab interface.
- Installable directly to iOS and Android home screens as a standalone app (`display: standalone`) with offline support.

---

## Tech Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript (zero external frameworks or build tools)
- **Storage:** `localStorage` + StorageManager `persist()` API + JSON Export/Import
- **Mobile / Offline:** Web App Manifest (`standalone`), Service Worker, Apple Touch Meta Tags
- **Voice Input:** Browser Web Speech API (`SpeechRecognition`)
- **Hosting & Analytics:** Vercel Static Deployment + Vercel Web Analytics

---

## Running Locally

Because the entire application is self-contained in [`index.html`](index.html):

```bash
git clone https://github.com/Adilpxy/Khata.git
cd Khata
open index.html
```

Or serve it with any static server (required for Service Worker / PWA install testing):

```bash
npx serve .
```
