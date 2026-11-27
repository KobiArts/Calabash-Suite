# Calabash Suite — GitHub Pages Offline PWA

## Files
- `index.html` — your original app, with PWA metadata and service-worker registration added.
- `manifest.webmanifest` — install identity, launch URL, display mode and icons.
- `sw.js` — caches the app shell and serves the app when offline.
- `icons/` — install icons.

## Publish on GitHub Pages
1. Create/open the GitHub repository you want to use.
2. Upload **all the contents of this folder** (not just the ZIP) into the repository's publishing branch/root.
3. Ensure `index.html`, `manifest.webmanifest`, `sw.js`, and the `icons` folder are at the same repository level.
4. In **Settings → Pages**, publish from the branch and folder where you uploaded the files (usually `main` and `/root`).
5. Open the HTTPS GitHub Pages URL in Chrome while online and wait a few seconds for the first visit to finish.
6. Refresh once. Chrome should then offer **Install Calabash** from the address-bar install icon or Chrome menu → Cast, save and share → Install page as app (wording may vary).

## Offline use
The first successful online visit installs the service worker and caches the app shell. Open the installed app once while online, then test by disconnecting the internet and reopening it. Google Fonts are optional and may fall back to system fonts offline.

## Important
- Keep the repository path and file names as provided. The relative URLs are configured for a GitHub project site such as `https://username.github.io/repository-name/`.
- If you already installed an older Calabash PWA from the **same origin and scope**, Chrome may treat this as the same app identity. To keep this PWA separate, use a different repository/site origin or uninstall the old PWA first. Do not change the existing Calabash Business Manager if you need to preserve it.
- This package does not sync data between computers. Existing app data remains in that browser profile's local storage unless the app itself provides backup/restore.
