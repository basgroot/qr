# QR Code Generator

A single-file, zero-dependency QR code generator that runs entirely in the browser. No build step, no server, no install.

## Usage

Open `index.html` in any modern browser and:

1. Type or paste text (or a URL) into the input field.
2. Click **Generate** (or press `Enter`).
3. The QR code appears below the form.

## Logo overlay (optional)

A logo can be embedded in the centre of the QR code:

1. Click **Upload logo** and pick any image file (PNG with transparency works best).
2. A small preview appears next to the button.
3. Click **Generate** — the logo is drawn centred on the QR code.
4. To remove the logo, click the **×** button next to the preview.

When a logo is present, error correction is automatically raised to level **H** (30 % redundancy), keeping the code scannable despite the overlaid image.

## How it works

| Concern | Detail |
|---|---|
| QR encoding | [`qrcode`](https://github.com/soldair/node-qrcode) loaded from jsDelivr CDN |
| Logo compositing | Canvas 2D API — logo drawn on top of the QR canvas after generation |
| Logo loading | `FileReader` + `HTMLImageElement` — no data ever leaves the browser |

## Files

```
index.html   — entire application (HTML + CSS + JS, ~250 lines)
README.md    — this file
```

## Browser support

Any browser that supports the Canvas 2D API and `FileReader` (all modern browsers).
