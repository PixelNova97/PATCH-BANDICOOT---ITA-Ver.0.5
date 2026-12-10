[README.md](https://github.com/user-attachments/files/36176381/README.md)
# 🎮 Patch Bandicoot ITA — Crash Bandicoot (PS1 PAL)

![Patch](https://img.shields.io/badge/patch-0.5-orange)
![Traduzione](https://img.shields.io/badge/traduzione-V66-green)
![Piattaforma](https://img.shields.io/badge/piattaforma-PlayStation%201-blue)
![Lingua](https://img.shields.io/badge/lingua-Italiano-red)
![Stato](https://img.shields.io/badge/stato-completa-brightgreen)

Localizzazione italiana completa di **Crash Bandicoot** (PS1 PAL, **SCES-00344**).

La patch trasforma l'originale inglese nella versione italiana: **testi, texture, menu, nomi dei livelli, strisce di caricamento, dialoghi e voce del boss finale**.

> Il file originale non viene mai modificato: la patch crea una copia separata sul Desktop.

## 📸 Screenshot

| | |
|---|---|
| ![Menu OPZIONI](screenshots/01_opzioni.png) | ![Boss finale](screenshots/02_boss.png) |
| ![Striscia FORTEZZA NATIVA](screenshots/03_striscia.png) | ![Texture MUSICA - stato nero](screenshots/04_musica_nero.png) |
| ![Texture MUSICA - stato verde](screenshots/05_musica_verde.png) | ![Banner CARICANDO](screenshots/06_caricando.jpg) |

## ✨ Cosa contiene la patch

- Testi e menu tradotti (OPZIONI, EFFETTI SONORI, MUSICA, ESCI, ecc.)
- Nomi dei livelli e della mappa (SALA GEN., M. CASTELLO, SCORIE T., FORTEZZA NATIVA, ecc.)
- Strisce di caricamento ridisegnate (SALITA SCIVOLOSA, MACCHINARI DEL CASTELLO, FORTEZZA NATIVA, DR. NEO CORTEX, ecc.)
- Texture e targhe (MUSICA, CARICANDO, OPZIONI, EFFETTI SONORI, ESCI)
- Dialoghi di Cortex e N. Brio in italiano
- Voce del boss finale in italiano
- Correzione del checksum del chunk del boss
- Tutte le modifiche fino alla **V66**

## 📋 Requisiti

- **Crash Bandicoot** PS1 PAL, versione originale **SCES-00344**
- Immagine BIN raw **MODE2/2352** da **629.623.344 byte**
- Il programma accetta sia il **BIN** sia il **CUE**

SHA256 dell'originale:
`5CE711E16FDC01FE7796D0B9A56A3CF57EE1B89338784024F6A884AE847FF4C0`

## 🚀 Come si usa

1. Avvia `Patch Bandicoot ITA.exe`.
2. Premi **SELEZIONA FILE** e scegli il BIN originale o il CUE.
3. Attendi la verifica: se il file è corretto, il pulsante **CONVERTI** si attiva.
4. Premi **CONVERTI** e attendi la fine della conversione.
5. Sul Desktop vengono creati:
   - `<nome>_ITA.bin`
   - `<nome>_ITA.cue`
6. Carica il file `_ITA.cue` nell'emulatore.

Durante la conversione viene mostrata una barra di avanzamento. Alla fine compare **"File generato"** e viene riprodotto il suono della maschera Aku Aku.

## 📦 File

| File | Descrizione |
|---|---|
| `Patch Bandicoot ITA.exe` | Programma di patch per Windows |
| `LEGGIMI_PATCH.txt` | Istruzioni rapide |
| `screenshots/` | Screenshot e risultati della traduzione |
| `Patch Bandicoot ITA_Ver.0.5.zip` | Archivio del programma |

## 🔧 Note tecniche

- La patch lavora **in place**: stessa dimensione del BIN, stessi LBA, nessuna modifica alla struttura del disco.
- Ogni chunk modificato ha il **checksum ricalcolato** (seed `0x12345678`, somma del byte + rotazione a sinistra di 3 bit).
- I settori modificati hanno **EDC/ECC** ricalcolati.
- La patch verifica il **SHA256** del file di partenza e quello del file prodotto: se il risultato non è esatto, il file viene eliminato.
- Il file di partenza viene aperto in sola lettura.

### Checksum

| File | SHA256 |
|---|---|
| `Patch Bandicoot ITA.exe` | `E068C8F4E08CD25719C5E37B6187C3953D4945F9E27C22A23D3725259C9A4319` |
| BIN V66 prodotto `<nome>_ITA.bin` | `47791F2C876DB16FC52907004C94C8D6EF6CA2043C3A8E5D21C4D7A942DFFA3C` |
| BIN originale `SCES-00344` | `5CE711E16FDC01FE7796D0B9A56A3CF57EE1B89338784024F6A884AE847FF4C0` |

## 👥 Crediti

Patch italiana realizzata da:

- **Pixel Nova** — traduzione, adattamento, grafica
- **OpenCode** — analisi, programmazione, patch binaria e strumenti

Versione programma: **0.5** — traduzione: **V66**

## ⚠️ Disclaimer

Questa è una **traduzione amatoriale non ufficiale**. Non è affiliata a Sony, Activision, Naughty Dog o ai rispettivi aventi diritto. Non contiene file del gioco: è necessario possedere una copia originale di *Crash Bandicoot* (SCES-00344).

---

## 🇬🇧 English

Unofficial Italian localization patch for **Crash Bandicoot** (PS1 PAL, **SCES-00344**). It turns the original English release into the complete Italian version: texts, textures, menus, level names, loading strips, Cortex/Brio dialogues and the final boss voice. The original file is never modified: the tool creates a separate `_ITA.bin` + `_ITA.cue` on the Desktop.

**Requirements:** original PAL SCES-00344 BIN (MODE2/2352, 629,623,344 bytes) or its CUE.
**Usage:** run `Patch Bandicoot ITA.exe` → select the BIN/CUE → Convert → load the generated `_ITA.cue`.
**Credits:** Pixel Nova (translation, adaptation, graphics) and OpenCode (analysis, programming, binary patch, tools). Program version 0.5 — translation V66.
