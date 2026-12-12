# Racing Simulator

A browser racing game packaged for GitHub Pages, with the custom orange-car app icon and installable PWA support.

## Publish it on GitHub

1. Create a new GitHub repository (for example, `racing-simulator`).
2. Upload **all files and folders inside this ZIP** to the repository's root. Keep the `icons` folder intact.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
5. Wait for GitHub Pages to publish. Your game URL will look like `https://YOUR-USERNAME.github.io/racing-simulator/`.

## Install it on Android

1. Open the published GitHub Pages URL in Chrome.
2. Open Chrome's menu and choose **Install app** or **Add to Home screen** (the wording can vary).
3. Confirm. The Racing Simulator icon will be added to your home screen.

## Sounds

The game currently generates its engine/rev and road-effect sounds in the browser using the Web Audio API. There are no separate audio files in the original game, so none are missing from this package. Tap **Start race** to initialize audio; your browser may require that first interaction before sound can play.

## Notes

- The game is self-contained and does not require external JavaScript libraries.
- GitHub Pages serves the game over HTTPS, which is required for service workers and PWA installation.
- The service worker caches the game and icon files for repeat/offline loading after the first successful visit.
