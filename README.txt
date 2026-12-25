Theo's Molecules: offline Android app
====================================

This folder is a complete offline web app (a "PWA"). Android needs to load it
once from a secure (https) web address. After that it installs like an app,
gets its own icon and works with no internet connection.

1. Put this folder online (free), for example with GitHub Pages:
   - Create a new repository on github.com and upload everything in this folder
     (index.html must sit at the top level of the repository).
   - In the repository, go to Settings > Pages, choose "Deploy from a branch",
     pick the main branch and the root folder, then Save.
   - After a minute or two, GitHub shows the site's address
     (https://<your-username>.github.io/<repository-name>/).
   Any other static web host that serves https works too.

2. On the Android tablet, open that address in Chrome.

3. Tap the menu (three dots), then "Install app" or "Add to Home screen".

4. Open it once from the new icon while still online, so it can save itself.
   From then on it works offline.

Installing a new version
------------------------
When a new version is ready (for example, with more molecules), upload the new
files over the old ones on GitHub. Then open the app once while online, close it
fully, and open it again to see the changes.
(Technical note: sw.js holds the cache name. Each new version changes
'molecule-cards-v6' to the next number so tablets refresh everything.)
