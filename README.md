# Beat Maker – install on an Android tablet with GitHub Pages

This folder holds everything GitHub Pages needs. `index.html` is the Touch edition.

| File | What it does |
|---|---|
| `index.html` | The app (copy of `beat-maker-Touch.html` with install lines added) |
| `manifest.webmanifest` | App name, icon and full-screen mode for Android |
| `sw.js` | Service worker: saves the app on the tablet so it opens offline |
| `icon-192.png`, `icon-512.png` | Home-screen icons |

## 1. Create the GitHub site (one time)

1. Sign in at github.com. Click **+** (top right) → **New repository**.
2. Name it, for example `beat-maker`. Select **Public**. Click **Create repository**.
3. On the new page, click **uploading an existing file**.
4. Drag the **five files** from this folder into the browser (not the folder itself, and you don't need this README).
5. Click **Commit changes**.
6. Open **Settings** → **Pages**. Under **Branch**, select **main** and **/ (root)**. Click **Save**.
7. Wait 1–2 minutes and refresh. The address appears at the top:
   `https://YOUR-NAME.github.io/beat-maker/`

## 2. Install on the tablet (one time)

1. On the tablet, open **Chrome** and go to the address from step 1.7.
2. Tap **⋮** → **Add to home screen** (or **Install app**) → **Install**.
3. Open Beat Maker from the home screen. It runs full screen, with no address bar.

## 3. Update the app later

1. Make the change in `beat-maker-Touch.html`, then copy it here as `index.html`
   (keep the install lines near the top and the `serviceWorker` lines at the end – or ask Claude to rebuild this folder).
2. In the repository on GitHub, click **Add file** → **Upload files**, drag in the new `index.html`, click **Commit changes**.
3. Wait 1–2 minutes. Close and reopen the app on the tablet while online. It always loads the newest version when online,
   so no reinstall is needed.

## Notes

- Your songs are saved in the tablet's browser storage, not on GitHub. Uninstalling the app or clearing Chrome's site data
  deletes them – use **File → Save project (.json)** in the app to keep copies.
- Offline, the app opens from the copy saved on the tablet.
- A public repository means anyone with the link can open the app. Your songs stay private on the tablet.
