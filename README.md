# My Routine — Daily Rhythm

A mobile-friendly routine dashboard based on the supplied daily schedule.

## PWA features
- Installable from supported browsers (HTTPS required; GitHub Pages provides HTTPS).
- Web app manifest with 192px, 512px and maskable app icons.
- Service worker caches the app shell for offline use.
- Home-screen launch in standalone app mode.
- Install prompt button where the browser supports it; otherwise it shows browser-menu instructions.

## Publish
Upload all files and folders in this project to the root of your GitHub Pages repository. Keep `manifest.json`, `sw.js`, and the `icons/` folder alongside `index.html`.

After deployment, open the site once online. The service worker installs and caches the app. On Android Chrome, use the Install app button or browser menu > Install app / Add to Home screen.
