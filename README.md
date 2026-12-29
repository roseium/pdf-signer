# PDF Signer

A lightweight, **100% local & offline** application for adding handwritten/typed signatures and custom company seals to PDF documents—available both in the browser via **GitHub Pages** and as a portable **Windows `.exe`**.

**Live Web App:** https://roseium.github.io/pdf-signer/\
**Latest Windows Download:** Grab `pdf-signer-*.exe` from the [Releases](https://github.com/roseium/pdf-signer/releases) page.

---

## Features

* **100% Private & Offline:** All PDF rendering, stamping, and exporting happens locally on your device. No files are ever uploaded, and all libraries/fonts are bundled inside `vendor/`.
* **Signature Studio:**
  * **Draw** smooth handwritten signatures with ink color and brush width controls.
  * **Type** signatures in four cursive/serif styles (*Great Vibes*, *Dancing Script*, *Caveat*, *Playfair Display*).
  * **Upload** a PNG/JPG photo of a signature with live **white-background removal** and threshold adjustment.
* **Company Seal Studio:**
  * **Generate** circular or rectangular corporate stamps with curved top/bottom text, center label, optional date, ink colors, decorative stars, and realistic ink texture.
  * **Upload** existing seal/stamp images with automatic white-background removal.
* **Persistent Stamp Library:** Saves your signatures and seals locally in `localStorage` for one-click placement across documents and pages.
* **Interactive Canvas Editing:** Drag to position, resize from the corner (aspect-ratio locked), adjust opacity and rotation, duplicate, apply to all pages, or remove with `Delete` / `Backspace`.
* **Accurate PDF Export:** Converts overlay coordinates, opacity, and center-anchored rotation directly into PDF point coordinates and downloads `<filename>-signed.pdf`.

---

## How to Use

### Option 1: Web Browser (GitHub Pages)

1. Open <https://roseium.github.io/pdf-signer/>.
2. Click **Choose PDF File** (or drag and drop a PDF into the workspace).
3. Create or upload a signature/company seal, place it on the page, and adjust its position, size, rotation, or opacity.
4. Click **Export PDF** to download your signed document.

### Option 2: Windows Portable `.exe`

1. Download the latest `pdf-signer-*.exe` from **[Releases](https://github.com/roseium/pdf-signer/releases)**.
2. Double-click to run—no installation or internet connection required.
3. *(If Windows SmartScreen displays an "unrecognized app" prompt because the build is unsigned, click **More info → Run anyway**.)*

---

## Project Structure

```text
pdf-signer/
├── index.html                        # Self-contained UI & client-side PDF logic
├── main.js                           # Electron desktop window wrapper
├── package.json                      # Electron & electron-builder config
├── vendor/                           # Local offline assets (Tailwind, pdf.js, pdf-lib, fonts)
└── .github/workflows/
    ├── build-exe.yml                 # Builds & attaches Windows .exe to Releases
    └── vendor-assets.yml             # Downloads/updates local vendor/ assets
```

## Privacy Note

* PDF files are processed strictly in memory inside your browser or Electron window and are never transmitted over the network.
* Saved signatures and seals in the **Library** are stored locally via `localStorage` (separate between your web browser and the desktop `.exe`).

## Tech Stack

* Vanilla HTML, CSS, and JavaScript
* [Tailwind CSS](https://tailwindcss.com/) (bundled locally)
* [pdf.js](https://mozilla.github.io/pdf.js/) `3.11.174` (PDF rendering, bundled locally)
* [pdf-lib](https://pdf-lib.js.org/) `1.17.1` (PDF export, bundled locally)
* [Electron](https://www.electronjs.org/) + [electron-builder](https://www.electron.build/) (Windows `.exe` packaging via GitHub Actions)

## License

MIT — see [LICENSE](LICENSE) for details.