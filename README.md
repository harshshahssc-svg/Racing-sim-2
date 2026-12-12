# Racing Simulator

A GitHub Pages-ready installable web app package for the original Racing Simulator game.

## Included
- `index.html` — original game, with PWA metadata and service-worker registration added.
- `manifest.webmanifest` — install name, display mode, scope, orientation, and icon declarations.
- `sw.js` — offline app-shell caching.
- `icon-192.png`, `icon-512.png`, `icon-512-maskable.png` — the orange-car app icon in the required sizes.
- `.nojekyll` — keeps GitHub Pages from applying Jekyll processing.

## Publish on GitHub Pages
1. Extract this ZIP.
2. Upload **all files inside this folder** to the root of your repository (not the ZIP itself and not an extra nested folder).
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/(root)`, then Save.
5. When deployment finishes, open the Pages website URL in Chrome on Android.

## Install on Android
Open the published HTTPS website in Chrome. Use Chrome's menu and choose **Install app** or **Add to Home screen** if offered.

## Audio
The game uses its existing in-game browser audio code; there are no separate sound files to upload. Start a race and interact with the game to activate browser audio.

## Important
GitHub Pages must be enabled for the repository before the app can be installed. This ZIP prepares the files; it does not publish the site or install it automatically.
