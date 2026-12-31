# Watch list

A watch list for movies and series that syncs between laptop and phone.

**Live app:** https://darshan0333.github.io/watchlist/

## Features

- Separate tabs for Today, Missed, Movies, Series and Completed
- Schedule a title with no date, on specific dates, every day or on certain weekdays
- Season and episode tracking for series
- Watched episodes grouped under each series
- Edit entries and tag where to watch (Netflix, Prime Video, JioHotstar and more)
- Google sign-in with sync across devices
- Installable as an app, and opens offline after the first visit

## Built with

HTML, CSS and JavaScript (no build step), Firebase Authentication, Cloud Firestore, a service worker and GitHub Pages.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The app |
| `config.js` | Firebase project settings |
| `sw.js` | Offline caching |
| `manifest.json` | App name and icons for installing |
| `icon-192.png`, `icon-512.png` | App icons |

## Run your own copy

1. Fork this repository.
2. Create a project at [Firebase](https://console.firebase.google.com) and add a Web app.
3. Replace `config.js` with your own settings:

   ```js
   const firebaseConfig = {
     apiKey: "...",
     authDomain: "...",
     projectId: "...",
     appId: "..."
   };
   ```

4. In **Authentication**, enable Google sign-in and add `<your-username>.github.io` to the authorized domains.
5. Create a **Firestore** database and publish these rules:

   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /users/{uid}/{doc=**} {
         allow read, write: if request.auth != null && request.auth.uid == uid;
       }
     }
   }
   ```

6. In the repository, go to **Settings → Pages** and deploy from the `main` branch, `/ (root)`.

## Install

- **Android (Chrome):** menu **⋮ → Add to Home screen → Install**
- **iPhone (Safari):** **Share → Add to Home Screen**
- **Laptop (Chrome):** click **Install** in the address bar
