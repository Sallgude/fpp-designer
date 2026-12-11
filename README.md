# FPP Pattern Designer

Design foundation paper piecing patterns: draw straight seams, colour the pieces, and print full-size patterns.
This is the installable version. After the first visit it works offline, on a computer or a phone.

## Files

- `index.html`: the designer
- `manifest.webmanifest`: lets phones and computers install it as an app
- `sw.js`: keeps a copy on the device so it works offline
- `icons/`: app icons

## Updating

Replace `index.html` with the new version, then open `sw.js` and change the `VERSION` line (any new text, such as today's date).
Installed copies pick up the new version the next time they're opened with an internet connection.

Your designs are kept in each browser on each device. Use Save design / Open design to move them between devices.
