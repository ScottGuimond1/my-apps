# Last Call — Cocktail Finder

Enter the bottles you have on hand and it shows which cocktails you can make (plus ones you're an ingredient or two away from). Works fully offline.

## Host it free on GitHub Pages

1. Go to **github.com**, sign in (free account).
2. Click **+ → New repository**. Name it (e.g. `my-apps`), choose **Public**, tick **Add a README**, click **Create repository**.
3. Click **Add file → Upload files**. Drag this **entire `cocktails` folder** into the page. Click **Commit changes**.
4. Go to **Settings → Pages**. Set **Source: Deploy from a branch**, **Branch: main**, **Folder: / (root)**, click **Save**. Wait about a minute.
5. Your app is live at:
   `https://YOUR-USERNAME.github.io/my-apps/cocktails/`

Open that link on your phone → browser menu → **Add to Home Screen** (iPhone/Safari) or **Install app** (Android/Chrome).
It then runs full-screen and works offline.

## Files in this folder
- **index.html** — the app (open this / point GitHub Pages here).
- **manifest.webmanifest**, **sw.js**, **icon-*.png** — make it installable with a custom icon and offline caching. Keep them next to index.html.
- **LastCall.html** — an all-in-one single file (no other files needed). Handy for AirDrop/email; just open it and Add to Home Screen.

Tip: keep index.html, the manifest, sw.js and the icons together in the same folder — the paths are relative, so a subfolder works fine.
