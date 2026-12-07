# JARVIS Voice Console

A voice-activated assistant that runs in the browser. Say "Jarvis" followed by a command.
It installs as an app on desktop and Android, and works from a plain link.

## Put it on GitHub and get a shareable link

1. Create a free account at github.com and click **New repository**.
2. Name it (for example `jarvis`), set it to **Public**, and create it.
3. On the new repo page click **uploading an existing file**, then drag in **everything in this folder**
   (`index.html`, `manifest.json`, `sw.js`, `.nojekyll`, and the `icons` folder).
   Dragging the whole folder contents keeps the `icons` folder structure. Click **Commit changes**.
4. Go to **Settings > Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**,
   choose branch **main** and folder **/ (root)**, then **Save**.
5. Wait a minute or two. The page will show your link:
   `https://YOUR-USERNAME.github.io/jarvis/`
6. Email that link to anyone.

## Installing it as an app (what to tell people)

- **Chrome or Edge on a computer:** open the link, then click **Install App** on the page
  (or the install icon at the right end of the address bar).
- **Android (Chrome):** open the link, tap the menu (three dots), then **Install app** / **Add to Home screen**.
- **iPhone/iPad:** Safari can add it to the Home Screen (Share > Add to Home Screen), but Apple's browsers
  don't support the speech recognition this app relies on, so voice commands will not work there.
- **Firefox:** speech recognition isn't supported, so use Chrome or Edge.

The first time someone clicks **Enable Microphone** their browser asks for permission once.
Location and notification permissions are asked for when a command needs them (weather, navigation, reminders).

## Updating the app later

Upload the new `index.html` to the repo (the pencil/upload option replaces the old one), then open `sw.js`
and change `CACHE_VERSION` (for example `jarvis-v1` to `jarvis-v7`) so installed copies pick up the new version.

## Files

- `index.html`  the whole app
- `manifest.json`  app name, colors, icons (makes it installable)
- `sw.js`  service worker (installability and offline loading of the app shell)
- `icons/`  app icons
- `.nojekyll`  tells GitHub Pages to serve the files as-is
