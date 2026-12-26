# CardVault Personal 2.1

Static mobile-first PWA. No account, database server, paid API or subscription required. **This repository contains app code only. Do not upload any private backups or photos here.**

## Deployment
1. Create a new public GitHub repository named `cardvault` (GitHub Free supports Pages for public repositories).
2. Upload the files from this package into the repository root. Commit to `main`.
3. Settings > Pages > Deploy from a branch > `main` > `/ (root)` > Save. Open the published URL displayed in Pages settings.
4. On Android Chrome, use the menu > Install app / Add to home screen. Open it, go to Settings > Import / restore backup and select your private collection JSON from Downloads or your cloud drive. Confirm replacement.
5. Export regular full backups to personal OneDrive or Google Drive. Share backup uses the Android share menu if file sharing is supported; otherwise download and move it using My Files. CSV exports open in Excel. This does not provide live sync. Restore replaces the existing collection, not merges it.

## Card scanning
Capture a photo, copy the identification prompt to ChatGPT, attach the same photo, paste the returned JSON, review and save. Or enter details manually and match existing cards by number and set. No automatic recognition or live price API; eBay sold links and ChatGPT research are available separately. Cards and images stay in local browser storage (IndexedDB, with limited localStorage fallback); the device can clear it. The public site contains only code. Anyone who can access your unlocked browser profile can access your collection. No app-level encryption or login. Request persistent storage in Settings and keep backups anyway. Offline after first successful service-worker installation; ChatGPT and pricing research require internet.

## Update
Upload only updated app files to the same repository, preserving the URL. Export a backup before updating. The app stores data separately from source files. Do not host earlier preloaded builds.

## New in 2.1: multiple-card scanning
Select Scan > Multiple cards. Capture individual cards one at a time, select multiple gallery photos, or capture a group photo and draw a rectangle around each card to add separate crops. Download numbered contact sheets and attach them to ChatGPT using the batch prompt. Paste the returned JSON array, review all cards and save together. Maximum 30 cards per batch. The unsaved batch is in memory only; save before closing or refreshing. No automatic crop detection or live AI API. Update index.html and sw.js in the existing repository root (same URL); back up the collection first. No private card images or data are included.
