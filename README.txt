SCRIBE v1.7.0 - install as an app (PWA)
=====================================
Service workers only run from a web address (https), not from a file on your computer, so the app folder has to be hosted once.
Everything stays free and needs no build step. Your scripts are never uploaded: they live in your browser (IndexedDB) and, if you choose a save folder, on your disk.

OPTION A - Netlify Drop (about 1 minute)
  1. Go to https://app.netlify.com/drop and drag this whole folder onto the page.
  2. Open the https address it gives you.

OPTION B - GitHub Pages
  1. Create a repository and upload every file in this folder to its main branch.
  2. Settings > Pages > deploy from the main branch (root).
  3. Open https://<your-name>.github.io/<repository>/

OPTION C - Cloudflare Pages
  Create a Pages project and upload this folder as a "direct upload".

INSTALLING
  Desktop Chrome / Edge: open the address, click the install icon at the right of the address bar (or menu > Install Scribe).
  Android Chrome: menu > Install app.
  iPhone / iPad Safari: Share > Add to Home Screen.

MOVING YOUR EXISTING SCRIPTS (data is stored per web address)
  1. In your old Scribe file: menu > Back up all.
  2. In the installed app: Settings > Import a file, and pick that backup (.json).
  3. If you use a save folder: Settings > Choose folder > pick the same folder. Scribe loads everything it finds there.

UPDATING
  Upload the new files over the old ones. Installed copies update the next time they are opened online.
  (sw.js names its cache after the version, so old caches are removed automatically.)

FILES
  index.html              the app (identical to Scribe-v1.7.0.html)
  manifest.webmanifest    name, colours and icons
  sw.js                   offline cache
  icon-*.png              app icons
