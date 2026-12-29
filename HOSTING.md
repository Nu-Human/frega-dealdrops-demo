# Hosting the DealDrops demo (for Chris)

This folder is a clickable demo (with placeholder pictures in place of product and food photos) of the customer side of DealDrops, for the "Coming soon" menu item in the Frega app.

## Put it live

1. Upload the whole folder, unchanged, to a path on the Frega web server, for example `https://app.fregaforce.com/demo/`.
2. Keep the folder structure: the screens (`*.dc.html`), `assets/` and `_runtime/` must stay side by side.
3. Point the "Coming soon" menu item at `/demo/` (or `/demo/DemoStart.dc.html`). `index.html` sends people straight to the start screen.

Nothing else is needed: no build step and no server code. Any static web server works. The `.dc.html` files must be served as `text/html`, which most servers already do for files ending in `.html`.

## What was tested (29 Dec 2026)

- Served from a local web server and tapped through at phone size (390 x 844).
- All 16 screens you can reach from the start screen open, and every link lands on a screen in this folder.
- All pictures load from `assets/`.
- Links to parts of Frega not in the demo open `ComingLater.dc.html`.
- "Back to Frega" links go to `https://app.fregaforce.com`. Change them if the app lives elsewhere.

## Notes

- Fonts (Lato) load from Google Fonts, so they need an internet connection.
- The browser may log two harmless 404s for `{{slideImg}}` and `{{c.img}}`: it tries those placeholders for a moment before the page fills in the real pictures.
- Nothing in the demo buys, pays or sends anything.

## Full screen on a phone

`manifest.webmanifest` and the icons let the demo be added to a phone's Home Screen. Opened from that icon it runs full screen, with no browser bar. Inside the Frega app itself this is not needed if the app is already installed to the Home Screen.
