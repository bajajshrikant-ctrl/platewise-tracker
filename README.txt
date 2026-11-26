PLATEWISE - PERSONAL PHOTO-FIRST NUTRITION TRACKER

FILES
- index.html: app
- manifest.webmanifest: Android install metadata
- sw.js: offline app shell
- icon-192.png and icon-512.png: install icons

IMPORTANT
This is a personal-use PWA. Food diary, weight entries, targets and API key are stored in this browser's local storage. The photo is sent to Google Gemini for AI analysis and is not saved to the diary as a full-resolution image. A small thumbnail is stored locally.
AI output is an estimate, not a medical measurement. Oil, hidden ingredients and portion depth are hard to infer from one photo.
A browser-side API key can be inspected by anyone with access to the device/browser. Do not use this setup as a public multi-user app.

FREE HOSTING / INSTALL
1. Create a GitHub account if needed.
2. Create a NEW PUBLIC repository named platewise-tracker.
3. Upload all files from this folder to the repository root (not the folder itself).
4. In repository Settings > Pages, select Deploy from a branch, branch main, folder /(root), then Save.
5. Wait for GitHub Pages to publish. Open the HTTPS site URL in Chrome on your Android phone.
6. In Chrome menu (⋮), choose Install app or Add to Home screen.
7. Open Platewise from the new home-screen icon.
8. In Settings inside the app, paste your Gemini API key and save.

GET A GEMINI API KEY
- Visit https://aistudio.google.com/app/apikey
- Create an API key and paste it into the app Settings.
- The app currently defaults to gemini-2.5-flash; if unavailable to your account, choose a currently enabled vision-capable Flash model in the selector/code.
- Check current free-tier quotas and privacy terms before use. Google states free-tier content may be used to improve products; do not upload sensitive photos.
- Set a billing budget/alerts if enabling paid billing. The app itself does not set a hard spending cap.

DATA PRIVACY
The GitHub repository contains only app code, not your food history or key. Keep the API key out of GitHub files. Local food/weight data stays in browser storage on the phone. Clearing Chrome site data can erase it; use Export backup regularly.
