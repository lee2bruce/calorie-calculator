CALORIE CALCULATOR — ANDROID HOME SCREEN PACKAGE

Files:
- index.html: your updated calculator
- manifest.json: app name and install settings
- icon.svg: app icon
- sw.js: offline caching support

INSTALL:
1. Extract this ZIP.
2. Upload all four files together to an HTTPS static host (for example, a static site hosting service).
3. Open the hosted website in Chrome on Android.
4. Use Chrome's menu and choose "Install app" or "Add to Home screen" (wording may vary).

Important:
- A PWA needs an HTTPS website (or localhost) to install and enable its service worker. Opening index.html directly from Downloads will not provide full PWA installation.
- Your calculator stores entries in browser local storage. Keep using the same installed app/browser profile so its saved data remains available.
- Offline support caches the app shell. The Google Fonts stylesheet may still need internet on first load.
