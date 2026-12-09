# PopPaint 3D

A drawing and 3D-painting app for Linux (Pop!_OS), inspired by Microsoft Paint 3D.
An independent remake — not affiliated with or endorsed by Microsoft.

## Features

- 2D drawing with 8 brushes (Marker, Pencil, Soft brush, Crayon, Watercolor, Spray, Calligraphy, Neon)
- Colours, shapes, text and stickers
- 3D shapes (Cube, Sphere, Cylinder, Cone, Pyramid, Prism, Donut, Diamond, Star 3D) — rotate, resize and spin
- Make 3D, Remove background, Magic erase, Crop, Area select
- Undo / Redo, bring-to-front / send-to-back
- Import photos, export PNG / JPG
- Projects save in the app

## Run it

```sh
npm install
npm start
```

## Build Linux packages

```sh
npm run dist
```

This builds an `.AppImage` and a `.deb` (x64) in `dist/`.

## Tech

Electron + HTML / JavaScript. The app UI is a single self-contained `app.html`
loaded by a small Electron shell (`main.js`).
