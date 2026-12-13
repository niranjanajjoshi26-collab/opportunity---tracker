OPPORTUNITY TRACKER - ANDROID PHONE STARTER

This is an installable Progressive Web App (PWA), not a native APK.
It can be hosted from a phone using GitHub Pages and added to the Android home screen.

EASIEST PHONE-ONLY SETUP:
1. Create/sign in to a GitHub account at https://github.com
2. In your browser, open GitHub and create a new PUBLIC repository named opportunity-tracker.
3. Upload all files in this folder (index.html, style.css, app.js, manifest.json, sw.js) to the repository root.
4. Open repository Settings > Pages.
5. Under Build and deployment, choose Deploy from a branch; select main and /(root), then Save.
6. Wait for the Pages URL to appear. Open it in Chrome on Android.
7. Chrome menu (⋮) > Add to Home screen / Install app.

LIMITATIONS:
- The app currently lists official opportunity portals; it does not scrape sites or guarantee that a vacancy is open.
- It does not yet send scheduled deadline notifications. Browser notification permission alone cannot schedule reliable reminders.
- Always verify eligibility, dates, stipend, and authenticity on the official source.
- Do not upload personal documents or bank details to unofficial sites.

To produce a native APK with scheduled push notifications, a later stage needs an Android build environment and a backend/scheduler.