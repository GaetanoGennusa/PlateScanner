<div align="center">

<img src="icon-192.png" alt="Icona di PlateScanner" width="96" height="96">

# PlateScanner

**Leggi le targhe italiane con la fotocamera del telefono.**

Inquadri una targa e le informazioni dei tuoi archivi compaiono sopra l'auto.

**[▶ Apri PlateScanner](https://gaetanogennusa.github.io/PlateScanner/)** · [English](README.en.md)

<img src="docs/badge/claude-code.svg" alt="built with Claude Code">
<img src="docs/badge/targhe.svg" alt="targhe: solo italiane">
<img src="docs/badge/pwa.svg" alt="app PWA">
<img src="docs/badge/javascript.svg" alt="JavaScript vanilla">
<img src="docs/badge/ocr.svg" alt="OCR Tesseract.js">

</div>

> [!IMPORTANT]
> **Al momento PlateScanner funziona solo con targhe italiane.** Le targhe di altri Paesi non sono supportate.

> [!NOTE]
> **App realizzata interamente in vibe coding** usando [Claude](https://claude.ai) e gli strumenti di [Claude Code](https://claude.com/claude-code).

| Scansione | Dettagli | Archivi |
| :---: | :---: | :---: |
| <img src="docs/img/scansione.png" alt="Scheda con i dati sopra la targa inquadrata" width="240"> | <img src="docs/img/dettagli.png" alt="Dettagli della targa e controlli ufficiali" width="240"> | <img src="docs/img/archivi.png" alt="Elenco degli archivi importati" width="240"> |

Auto, targhe e nomi nelle schermate sono inventati.

## Cosa fa

- **Legge la targa** dal vivo con la fotocamera oppure da una foto della galleria.
- **Mostra i tuoi dati sopra la targa**, se è presente in uno dei file che hai importato.
- **Importa i file che usi già**: Excel, ODS, CSV, TXT, PDF, Word (`.docx`) e JSON.
- **Cerca** per targa, anche parziale, per nome o per qualsiasi altro dato dell'archivio.
- **Porta ai controlli ufficiali gratuiti** di assicurazione (RCA) e revisione sul [Portale dell'Automobilista](https://www.ilportaledellautomobilista.it/), con la targa già copiata.
- **Conserva lo storico** delle ultime 50 targhe lette.
- **Funziona anche offline** dopo la prima apertura.

È gratuita, senza registrazione e senza abbonamenti.

## Come si usa

1. Apri [PlateScanner](https://gaetanogennusa.github.io/PlateScanner/) dal browser del telefono e consenti l'uso della fotocamera.
2. Per installarla, scegli **Aggiungi a schermata Home** dal menu del browser.
3. In **Archivi** importa un file con le tue targhe. Per provare puoi usare l'[archivio di esempio](docs/archivio-esempio.csv).
4. In **Scansiona** inquadra una targa, poi tocca la scheda per vedere i dettagli.

Nel file basta che ogni riga contenga una targa. Le altre colonne diventano i dati mostrati:

| Targa | Nome | Posto | Interno |
| --- | --- | --- | --- |
| AB123CD | Mario Rossi | B12 | 4 |
| EF456GH | Laura Bianchi | B13 | 7 |

## Limiti

- Dalla fotocamera e dalle foto legge il formato auto attuale, `AA 000 AA`. Il formato moto `AA 00000` è riconosciuto soprattutto scrivendo la targa a mano.
- La lettura può sbagliare, soprattutto con targhe lontane, mosse, sporche o poco illuminate. Controlla sempre la targa prima di usare il risultato.
- PlateScanner **non cerca il proprietario di un veicolo**: mostra solo i dati contenuti nei file che importi tu.

## Privacy

- Le immagini vengono analizzate nel browser e non vengono inviate a nessun server.
- Archivi e storico restano nella memoria del browser, sul tuo dispositivo. Se cancelli i dati del sito, li perdi.
- L'app scarica il carattere Inter da Google Fonts. I controlli ufficiali si aprono sul sito del Portale dell'Automobilista.
- Chi importa dati di altre persone è responsabile del loro uso nel rispetto del GDPR.

## Per chi sviluppa

È una PWA in HTML, CSS e JavaScript, senza framework e senza fase di build. Per avviarla in locale:

```bash
git clone https://github.com/GaetanoGennusa/PlateScanner.git
cd PlateScanner
python3 -m http.server 8000
```

Poi apri `http://localhost:8000`. Da un altro dispositivo la fotocamera richiede HTTPS.

| Percorso | Contenuto |
| --- | --- |
| `index.html` | Tutta l'app: interfaccia, riconoscimento targhe, archivi e ricerca |
| `sw.js` | Service worker per l'uso offline |
| `manifest.webmanifest` | Dati per l'installazione sulla schermata Home |
| `lib/`, `lang/` | Librerie e modello OCR inclusi nel progetto |
| `.github/workflows/pages.yml` | Pubblicazione su GitHub Pages a ogni push su `main` |

Quando cambi un file dell'app, aumenta il numero di versione di `CACHE` in `sw.js`, così i telefoni scaricano la nuova versione.

## Librerie incluse

| Libreria | Uso | Licenza |
| --- | --- | --- |
| [Tesseract.js](https://github.com/naptha/tesseract.js) | Lettura del testo (OCR) | Apache-2.0 |
| [SheetJS](https://sheetjs.com) 0.18.5 | File Excel, ODS, CSV e Word | Apache-2.0 |
| [PDF.js](https://github.com/mozilla/pdf.js) 4.10.38 | File PDF | Apache-2.0 |

Il testo della licenza è in [`lib/LICENSE-Apache-2.0.txt`](lib/LICENSE-Apache-2.0.txt).

## Diritti

Il codice di PlateScanner è visibile ma non ha una licenza di riuso: tutti i diritti restano all'autore. Le librerie incluse mantengono la propria licenza.
