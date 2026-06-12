# QR Code Toolkit

Two single-file, zero-build web apps that run entirely in the browser. No server, no install.

## Apps

| App | Path | Live | Purpose |
|---|---|---|---|
| **Generator** | `browser/index.html` | [Open](https://basgroot.github.io/qr/browser/) | Create QR codes from text/URLs, with optional centred logo overlay. |
| **Scanner** | `mobile/index.html` | [Open](https://basgroot.github.io/qr/mobile/) | Use a phone (or laptop) camera to scan and decode QR codes. |

## Generator (`browser/index.html`)

Open the file in any modern browser and:

1. Type or paste text (or a URL) into the input field.
2. Click **Generate** (or press `Enter`).
3. The QR code appears below the form.

### Logo overlay (optional)

1. Click **Upload logo** and pick any image file (PNG with transparency works best).
2. A small preview appears next to the button.
3. Click **Generate** — the logo is drawn centred on the QR code.
4. To remove the logo, click the **×** button next to the preview.

When a logo is present, error correction is automatically raised to level **H** (30 % redundancy), keeping the code scannable despite the overlaid image.

## Scanner (`mobile/index.html`)

A camera-based QR scanner intended primarily for mobile devices (also works on laptops with a webcam).

1. Open the page on the device. **It must be served over HTTPS** (or `localhost`) — browsers block camera access on plain `http://`.
2. Tap **Start camera** and grant the camera permission prompt.
3. Point the rear camera at a QR code; it decodes automatically (with a short vibration on supported devices).
4. The decoded value is shown below as plain text, with a **Copy** button to copy it to the clipboard.
5. The **estimated tilt angle** of the code at the moment of capture is shown (e.g. `~23° (licht schuin)`), and a live readout appears over the camera while scanning.
6. Use **Flip** to switch between front/rear cameras, or **Scan again** to restart.

### How decoding works

The scanner uses the browser's native **`BarcodeDetector`** API when available (fast, no extra work), and automatically falls back to the **[`jsQR`](https://github.com/cozmo/jsQR)** library (loaded from jsDelivr CDN) on browsers that lack it — notably most versions of Safari/iOS.

### Tilt-angle estimate

A QR code is physically square, so when it is tilted the perspective makes one pair of opposite edges shorter than the other (foreshortening). The scanner reads the four corner points (`code.location` from jsQR, `cornerPoints` from `BarcodeDetector`), compares the average length of the horizontal vs. vertical edges, and derives the tilt as `acos(short / long)`. Because it measures the QR's own edges, the estimate is unaffected by in-plane rotation. It is an approximation (single dominant tilt axis, no full perspective solve), so treat it as an indication rather than a precise measurement.

### Serving over HTTPS for testing

Camera access needs a secure context. Quick options:

```sh
# From the repo root, any static server works. Examples:
npx serve .            # then open the printed https/localhost URL
python -m http.server  # localhost only (fine for desktop testing)
```

To test on a real phone, expose `localhost` over HTTPS with a tunnel such as
`ngrok http 3000` (or similar) and open the generated `https://` URL on the phone.

## How the generator works

| Concern | Detail |
|---|---|
| QR encoding | [`qrcode`](https://github.com/soldair/node-qrcode) loaded from jsDelivr CDN |
| Logo compositing | Canvas 2D API — logo drawn on top of the QR canvas after generation |
| Logo loading | `FileReader` + `HTMLImageElement` — no data ever leaves the browser |

## Files

```
browser/index.html   — QR generator (HTML + CSS + JS)
mobile/index.html    — QR scanner   (HTML + CSS + JS)
README.md            — this file
```

## Browser support

- **Generator:** any browser with the Canvas 2D API and `FileReader` (all modern browsers).
- **Scanner:** any browser with `getUserMedia` (camera). Native decoding on Chrome/Edge/Android via `BarcodeDetector`; `jsQR` fallback covers Safari/iOS and others.
