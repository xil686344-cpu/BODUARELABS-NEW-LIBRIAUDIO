[🇬🇧 English](README.md) | **🇮🇹 Italiano** | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ LibriAudio

![LibriAudio: incolla il testo, premi play, segnalibro salvo](docs/screenshot-libriaudio-it.png)

![Demo LibriAudio: importa, leggi, segnalibro, spegnimento — passo passo](docs/demo-libriaudio-it.gif)

Web app, il tuo **studio di audiolibri locale**: incolla un testo o importa un .txt, i capitoli si dividono da soli, il TTS legge frase per frase con evidenziazione, il segnalibro riprende da dove eri, timer per addormentarti. Tutti i dati restano sul tuo dispositivo. Gira su **Mac, PC, iOS e Android**. ★ BoduareLabs ©.

## Funzioni

- 📚 Libreria con barre di progresso, divisione capitoli automatica (intestazioni multilingua)
- 🔊 TTS frase per frase con evidenziazione, segnalibro persistente, velocità 0.8–1.5×
- 🌙 Spegnimento programmato (5–60 min), salto capitoli, archivio CSV, ricerca full-text
- 🌐 5 lingue interfaccia, zero dipendenze, installabile, 100% offline

## Avvio rapido

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-LibriAudio.git
cd BoduareLabs-NEW-LibriAudio
```

1. Apri `index.html` (oppure `python3 server.py`).
2. + Libro: titolo, autore, incolla il testo o importa un .txt — salva.
3. Premi Riprendi: ascolta, pausa, il segnalibro è automatico.

## Privacy

Tutto resta sul tuo dispositivo (localStorage, testo nel browser).

## Monterey su Mac Pro 2013 (Trashcan): TIPS e WORKAROUND

Pensato per questo Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon 6-core, 64 GB di RAM, doppia AMD FirePro D500 — con macOS Monterey (12.x)**, l'ultimo macOS ufficiale per questa macchina. Catalina resta supportata: sotto trovi note aggiuntive per Monterey.

- **Browser**: su Monterey usa Chrome o Firefox aggiornati (Safari 16 va bene per le funzioni base; microfono e dettatura funzionano meglio su Chrome). Tutto gira in locale: apri `index.html` oppure `python3 server.py 808X` e vai su http://localhost:808X.
- **Microfono**: concedilo al browser in Impostazioni di Sistema → Privacy e Sicurezza; la dettatura usa la voce integrata del browser.
- **Installabile e offline**: su iPhone/Android Condividi → Aggiungi a Home; su Mac/PC funziona come pagina offline. Nessun account, nessun cloud.
- **WORKAROUND porte**: se la porta è occupata cambiala (`python3 server.py 8085`) o chiudi l'altra app — il Trashcan Pack usa 8081–8098.

## Licenza

**MIT © 2026 BoduareLabs** — testo completo in [`LICENSE`](LICENSE).










<p align="center">BoduareLabs ©</p>
