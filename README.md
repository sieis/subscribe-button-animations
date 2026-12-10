# Subscribe button animations

A browser tool for designing an animated subscribe button and exporting it as an MP4 overlay. The button slides up, a pointer presses it, and it flips to its subscribed state.

## Features

- Twelve style presets: classic, pixel arcade, isometric block, neon sign, synthwave, push 3D, frosted glass, sketchbook, brutalist, CRT terminal, comic pop and minimal mono
- Controls for text, colors, shape, effects (3D depth, pixelate, scanlines, grain, sparks) and motion
- Export at 1920×1080, 1280×720, 1080×1080 or 1080×1920, at 30 or 60 fps
- Green screen stage for keying over footage
- Settings persist in `localStorage`
- On phones, Save opens the share sheet so the video can go straight to Photos (iOS: Save Video; Android: Photos or Files). Desktop downloads the file.

Export uses WebCodecs with [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) (loaded from jsDelivr), and falls back to `MediaRecorder` where WebCodecs isn't available. In Chrome with `chrome://flags/#canvas-draw-element` enabled, the live HTML button is drawn into the canvas; elsewhere the canvas paints the button itself.

## Run locally

It's a single static page with no build step. Open `index.html` in a browser, or serve the folder:

```sh
npx serve .
```

## Deploy

Netlify reads `netlify.toml`: no build command, publish directory is the repo root.
