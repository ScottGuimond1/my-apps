# PantryFuel — Cook by the Numbers

Enter what's in your kitchen to see meals you can cook, sorted by protein/calories/carbs and blood-sugar impact. Includes a day planner, body-composition tools and GLP-1 support. Works fully offline.

## Host it free on GitHub Pages

1. Go to **github.com**, sign in (free account).
2. Click **+ → New repository**. Name it (e.g. `my-apps`), choose **Public**, tick **Add a README**, click **Create repository**.
3. Click **Add file → Upload files**. Drag this **entire `nutrition` folder** into the page. Click **Commit changes**.
4. Go to **Settings → Pages**. Set **Source: Deploy from a branch**, **Branch: main**, **Folder: / (root)**, click **Save**. Wait about a minute.
5. Your app is live at:
   `https://YOUR-USERNAME.github.io/my-apps/nutrition/`

Open that link on your phone → browser menu → **Add to Home Screen** (iPhone/Safari) or **Install app** (Android/Chrome).
It then runs full-screen and works offline.

## Files in this folder
- **index.html** — the app (open this / point GitHub Pages here).
- **manifest.webmanifest**, **sw.js**, **icon-*.png** — make it installable with a custom icon and offline caching. Keep them next to index.html.
- **PantryFuel.html** — an all-in-one single file (no other files needed). Handy for AirDrop/email; just open it and Add to Home Screen.

Tip: keep index.html, the manifest, sw.js and the icons together in the same folder — the paths are relative, so a subfolder works fine.
