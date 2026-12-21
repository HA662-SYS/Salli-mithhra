# Salli Mithura (සල්ලි මිතුරා) — Web App

A mobile-first, offline-first personal budget PWA for Sri Lankan spending in LKR.

## Run / install on Android
1. Extract the ZIP.
2. Upload the files and folders to a GitHub repository (keep `index.html`, `app.js`, `sw.js`, `manifest.webmanifest`, and `icon.svg` in the repository root).
3. In GitHub, open **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. Open the published HTTPS URL in Chrome on Android.
5. Chrome menu (⋮) → **Add to Home screen** / **Install app**.

A service worker caches the app shell after the first online load. Thereafter the core app works offline. Google Fonts are optional and may fall back to system fonts when offline.

## Included
- Dashboard with Safe-to-Spend Today: remaining Essentials + Lifestyle budgets divided by remaining days in the selected month.
- Monthly data switcher and LKR sample data on first launch.
- Quick expense input such as `KFC 1500`, bucket split configuration with exact percentages and auto-balance, extra income entry.
- Goals CRUD and five saving-tree progress stages, deposits and milestone badges.
- Loans, leasing, seettu and bills, installment payments logged to Essentials.
- Manual SMS paste parser with editable preview.
- Transaction search, filter, edit and delete.
- Monthly comparison chart, CSV export, print-to-PDF, JSON backup/restore.
- Light/dark theme, Sinhala/English toggle, local browser storage.

## Important web-platform limitations
- A normal web/PWA app cannot silently read incoming SMS in the background on Android. The SMS page is manual paste + review only. Automatic SMS retrieval requires a native Android app, Android SMS permissions, and Play policy compliance.
- A standard PWA cannot provide a reliable native Android home-screen widget. That requires a native Android companion/widget implementation.
- Biometric unlock and strong PIN-gated encryption are not implemented. The PIN field is a local preference only, not a security boundary. Do not store highly sensitive information in this demo.
- Cloud sync is not configured. Data stays in the browser's local storage on this device/browser. Use JSON backup regularly.
- Voice input, true multi-device sync, and automated month-end rollover are not implemented in this web build.

## Storage / backup
App data is saved in browser `localStorage` under `salli-mithura-v1`. Use Reports → Backup JSON to save a complete copy. Clearing browser site data may erase local records.

## Development notes
No build step or package install is required. This is a static PWA (HTML/CSS/JavaScript), selected to support phone-only deployment through GitHub Pages.
