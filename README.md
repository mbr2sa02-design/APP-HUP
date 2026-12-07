# My App Hub

A searchable launcher for your work apps. Installs like an app on a phone or computer and works offline.
Your app list is saved in the browser on each device (use Settings > Copy backup to move it).

## Install (3 steps)

An installable app must be served over **https** (opening index.html by double-click will work as a page but cannot be installed).

1. **Put the folder online** with any free static host:
   - Netlify: go to app.netlify.com/drop and drag the `app-hub` folder in.
   - or GitHub Pages: upload the files to a repo, then Settings > Pages > Deploy from branch.
2. **Open the link** in Chrome or Edge (computer / Android) or Safari (iPhone).
3. **Install:**
   - Chrome / Edge: click **Install app** in the page header (or the install icon in the address bar).
   - Android: menu > Install app.
   - iPhone: Share > Add to Home Screen.

## Test on your own computer
Run `python3 -m http.server 8080` inside this folder and open http://localhost:8080 (localhost can be installed too).

## Update later
Replace the files on your host. If the page looks old, change `V` in `sw.js` (for example `apphub-v2`) so devices fetch the new version.

## Files
- `index.html` the whole app
- `manifest.webmanifest`, `sw.js`, `icons/` make it installable and offline
