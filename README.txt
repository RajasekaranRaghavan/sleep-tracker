# Sleep Tracker PWA

This folder contains the installable Progressive Web App version of Sleep Tracker.

## Important: hosting is required
A PWA must be opened from an HTTPS website (or localhost during development). It cannot be installed as a full PWA by opening `index.html` directly from a phone's file manager.

## Deploy with GitHub Pages (free)
1. Create or sign in to a GitHub account.
2. Create a new **public** repository, for example `sleep-tracker`.
3. Upload the contents of this folder (`index.html`, `manifest.webmanifest`, `sw.js`, and the `icons` folder) to the repository root.
4. In the repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish the site. Open the HTTPS URL it provides on your Android phone in Chrome.
6. In Chrome, use **⋮ → Install app** (or **Add to Home screen**, depending on Chrome version).

## Move existing sleep records
The old file-based page and the hosted PWA have separate browser storage origins. Before switching, open the current file-based Sleep Tracker and tap **Backup data** to download `sleep-tracker-backup.json`. On the hosted PWA, tap **Restore backup** and select that JSON file. Keep the backup somewhere safe.

## Privacy
Sleep records are stored in the browser on the device. This app does not send sleep data to a server. The hosting provider serves the app files only.
