HABIT FLOW — iPHONE INSTALL PACKAGE

This is a Progressive Web App (PWA). It can be added to an iPhone Home Screen without App Store publishing.

IMPORTANT: iPhone requires the app to be served from a secure HTTPS website for service-worker/PWA installation. This ZIP is the app package; it is not itself an installable iOS .ipa.

FILES
- index.html: the app
- manifest.webmanifest: Home Screen app settings
- sw.js: offline caching
- icon-192.png / icon-512.png: app icons

PUBLISHING (one-time setup)
1. Create a GitHub account if you do not already have one.
2. Create a new public repository named habit-flow.
3. Upload all five files from this folder to the repository root.
4. In the repository, open Settings > Pages.
5. Under Build and deployment, choose Deploy from a branch, select main and /(root), then Save.
6. Wait for GitHub Pages to publish the site. It will show an HTTPS URL.

INSTALL ON YOUR IPHONE
1. Open the HTTPS GitHub Pages URL in Safari (not an in-app browser).
2. Tap the Share button.
3. Choose Add to Home Screen.
4. Keep the suggested name Habit Flow and tap Add.
5. Open Habit Flow from your Home Screen.

USAGE
- Tap the checkmark beside a habit to mark it complete.
- Tap a date in the calendar to review/update that day.
- Use Insights for monthly percentages, streaks and charts.
- Use Settings to add/remove habits and export a JSON backup.
- Data is stored locally on that iPhone/browser. Export a backup before clearing website data or changing devices.

REMINDERS LIMITATION
The reminder setting in this starter build stores your preferred reminder time but does not send scheduled notifications. Reliable scheduled notifications on iPhone web apps require Web Push infrastructure and a push server. This is not enabled in this package.

PRIVACY
No analytics or external tracking are included. Your check-ins remain in local browser storage unless you export them.
