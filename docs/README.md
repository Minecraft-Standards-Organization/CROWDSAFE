# CROWDSAFE Wiki

Static wiki for GitHub Pages. Every page is served from `index.html` with hash routes, for example `https://<user>.github.io/<repo>/#/security-screening`.

* `index.html` - the app shell
* `pages/*.html` - page contents, loaded by the router
* `pages.json` - sidebar navigation
* `assets/` - styles, script, logo, banners and screenshots

To publish: put these files in a repository (or a `docs/` folder), then enable GitHub Pages for that branch/folder.
To preview locally: `python3 -m http.server` in this folder, then open http://localhost:8000/.
