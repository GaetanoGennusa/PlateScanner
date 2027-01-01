<div align="center">

<img src="icon-192.png" alt="PlateScanner icon" width="96" height="96">

# PlateScanner

**Read Italian license plates with your phone camera.**

Point at a plate and the details from your own files appear right above the car.

**[▶ Open PlateScanner](https://gaetanogennusa.github.io/PlateScanner/)** · [Italiano](README.md)

<img src="docs/badge/claude-code.svg" alt="built with Claude Code">
<img src="docs/badge/plates.svg" alt="plates: Italian only">
<img src="docs/badge/pwa.svg" alt="app PWA">
<img src="docs/badge/javascript.svg" alt="JavaScript vanilla">
<img src="docs/badge/ocr.svg" alt="OCR Tesseract.js">

</div>

> [!IMPORTANT]
> **PlateScanner currently works with Italian license plates only.** Plates from other countries are not supported. The app interface is in Italian.

> [!NOTE]
> **Built entirely through vibe coding** with [Claude](https://claude.ai) and the [Claude Code](https://claude.com/claude-code) tools.

| Scan | Details | Files |
| :---: | :---: | :---: |
| <img src="docs/img/scansione.png" alt="Card with the details above the scanned plate" width="240"> | <img src="docs/img/dettagli.png" alt="Plate details and official checks" width="240"> | <img src="docs/img/archivi.png" alt="List of imported files" width="240"> |

The car, plates and names in the screenshots are made up.

## What it does

- **Reads the plate** live from the camera or from a photo in your gallery.
- **Shows your data above the plate** when it is in one of the files you imported.
- **Imports the files you already use**: Excel, ODS, CSV, TXT, PDF, Word (`.docx`) and JSON.
- **Searches** by full or partial plate, by name or by any other data in your files.
- **Links to the free official checks** for insurance (RCA) and vehicle inspection on the [Portale dell'Automobilista](https://www.ilportaledellautomobilista.it/), with the plate already copied.
- **Keeps a history** of the last 50 plates read.
- **Works offline** after the first visit.

It is free, with no sign-up and no subscription.

## How to use it

1. Open [PlateScanner](https://gaetanogennusa.github.io/PlateScanner/) in your phone browser and allow camera access.
2. To install it, choose **Add to Home screen** from the browser menu.
3. In **Archivi** (files), import a file with your plates. To try it out, use the [sample file](docs/archivio-esempio.csv).
4. In **Scansiona** (scan), point at a plate, then tap the card to see the details.

Each row only needs to contain a plate. The other columns become the data shown:

| Targa (plate) | Nome (name) | Posto (space) | Interno (unit) |
| --- | --- | --- | --- |
| AB123CD | Mario Rossi | B12 | 4 |
| EF456GH | Laura Bianchi | B13 | 7 |

## Limits

- From the camera and from photos it reads the current car format, `AA 000 AA`. The motorcycle format `AA 00000` is recognized mostly when you type the plate.
- Readings can be wrong, especially with plates that are far away, blurred, dirty or poorly lit. Always check the plate before relying on the result.
- PlateScanner **does not look up the owner of a vehicle**: it only shows data from the files you import.

## Privacy

- Images are analyzed in the browser and are not sent to any server.
- Files and history stay in the browser storage on your device. If you clear the site data, you lose them.
- The app downloads the Inter font from Google Fonts. Official checks open on the Portale dell'Automobilista website.
- Anyone who imports other people's data is responsible for using it in compliance with the GDPR.

## For developers

It is a PWA in HTML, CSS and JavaScript, with no framework and no build step. To run it locally:

```bash
git clone https://github.com/GaetanoGennusa/PlateScanner.git
cd PlateScanner
python3 -m http.server 8000
```

Then open `http://localhost:8000`. From another device, the camera requires HTTPS.

| Path | Contents |
| --- | --- |
| `index.html` | The whole app: interface, plate recognition, files and search |
| `sw.js` | Service worker for offline use |
| `manifest.webmanifest` | Home screen installation data |
| `lib/`, `lang/` | Bundled libraries and OCR model |
| `.github/workflows/pages.yml` | Deploys to GitHub Pages on every push to `main` |

When you change an app file, increase the `CACHE` version number in `sw.js` so phones download the new version.

## Bundled libraries

| Library | Used for | License |
| --- | --- | --- |
| [Tesseract.js](https://github.com/naptha/tesseract.js) | Text recognition (OCR) | Apache-2.0 |
| [SheetJS](https://sheetjs.com) 0.18.5 | Excel, ODS, CSV and Word files | Apache-2.0 |
| [PDF.js](https://github.com/mozilla/pdf.js) 4.10.38 | PDF files | Apache-2.0 |

The license text is in [`lib/LICENSE-Apache-2.0.txt`](lib/LICENSE-Apache-2.0.txt).

## Rights

The PlateScanner code is visible but has no license for reuse: all rights remain with the author. Bundled libraries keep their own licenses.
