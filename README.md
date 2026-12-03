# Maths Practice

Times tables and division up to 12 × 12, and addition and subtraction with numbers up to 99. Each question has a picture: a shaded rectangle on a 12 × 12 grid for × and ÷, and columns of ten for + and −. Tap the picture to see the answer, then tap again for the next question.

It's a Home Screen web app (PWA). It works offline once it has been opened, and each device keeps its own settings.

## Files

- `index.html` – the app
- `manifest.webmanifest` – the app's name, colours and icons
- `sw.js` – the service worker that makes it work offline
- `icons/` – Home Screen and app icons

## Put it on GitHub Pages

1. Create a new **public** repository on GitHub, for example `maths_pwa`. Leave it empty, with no README or licence.
2. From this folder, push the files:

   ```bash
   git init
   git add .
   git commit -m "Maths Practice PWA"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/maths_pwa.git
   git push -u origin main
   ```

   Or, on the new repo page, click **uploading an existing file**, drag in everything from this folder (including the `icons` folder), and click **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment*, set Source to **Deploy from a branch**, Branch to **main** and folder to **/ (root)**, then click **Save**.
4. After a minute or two it's live at `https://YOUR-USERNAME.github.io/maths_pwa/`.

## Install on iPhone or iPad

Open the address in **Safari**, tap **Share → Add to Home Screen**, keep **Open as Web App** on and tap **Add**. Open it once while online so it's saved for offline use.

## Updating later

Replace the changed files in the repo, and change `VERSION` in `sw.js` (for example to `maths-v2`). Devices get the new version the next time they open the app online. If one doesn't, close the app and open it again.
# maths_pwa
