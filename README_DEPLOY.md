# CreatorLIT

Production-ready static PWA build.

## Files

- `index.html` - main app
- `manifest.webmanifest` - PWA manifest
- `sw.js` - service worker for offline cache
- `icon.svg`, `icon-192.png`, `icon-512.png` - app icons
- `firebase.json` - Firebase Hosting config

## Notes

The app stores user data inside the browser using `localStorage`. It starts clean with no demo data.

## Upload to GitHub

1. Extract this ZIP file.
2. Open GitHub and create a new repository.
3. Click `Add file` then `Upload files`.
4. Upload all files from this extracted folder, not the ZIP file itself.
5. Click `Commit changes`.

## Deploy to Firebase Hosting

1. Create a Firebase project at `https://console.firebase.google.com`.
2. Copy your Firebase Project ID from Project Settings.
3. Install Firebase CLI:

```bash
npm install -g firebase-tools
```

4. Login:

```bash
firebase login
```

5. Open Terminal inside this folder and deploy:

```bash
firebase deploy --only hosting --project YOUR_PROJECT_ID
```

Replace `YOUR_PROJECT_ID` with your real Firebase Project ID.

## Update Later

After editing the app, run the same Firebase deploy command again.
