[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | **🇩🇪 Deutsch**

# ★ LibriAudio

![LibriAudio: Text einfügen, Play drücken, Lesezeichen sicher](docs/screenshot-libriaudio-de.png)

![LibriAudio-Demo: importieren, lesen, Lesezeichen, Timer — Schritt für Schritt](docs/demo-libriaudio-de.gif)

Web-App, dein **lokales Hörbuch-Studio**: Text einfügen oder .txt importieren, Kapitel teilen sich von selbst, TTS liest Satz für Satz mit Markierung, das Lesezeichen macht weiter wo du warst, Ausschalt-Timer zum Einschlafen. Alle Daten bleiben auf deinem Gerät. Läuft auf **Mac, PC, iOS und Android**. ★ BoduareLabs ©.

## Funktionen

- 📚 Bibliothek mit Fortschrittsbalken, automatische Kapitelteilung (mehrsprachige Titel)
- 🔊 Satz-für-Satz-TTS mit Markierung, dauerhaftes Lesezeichen, Tempo 0,8–1,5×
- 🌙 Ausschalt-Timer (5–60 Min), Kapitelsprung, CSV-Archiv, Volltextsuche
- 🌐 5 UI-Sprachen, keine Abhängigkeiten, installierbar, 100 % offline

## Schnellstart

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-LibriAudio.git
cd BoduareLabs-NEW-LibriAudio
```

1. Öffne `index.html` (oder `python3 server.py`).
2. + Buch: Titel, Autor, Text einfügen oder .txt importieren — speichern.
3. Fortsetzen drücken: hören, Pause, das Lesezeichen ist automatisch.

## Datenschutz

Alles bleibt auf deinem Gerät (localStorage, Text im Browser). Die interne Dokumentation ist auf Italienisch.

## Monterey auf Mac Pro 2013 (Trashcan): TIPPS und WORKAROUNDS

Gedacht für diesen Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — 6-Kern-Xeon, 64 GB RAM, doppelte AMD FirePro D500 — mit macOS Monterey (12.x)**, dem letzten offiziellen macOS für dieses Gerät. Catalina wird weiterhin unterstützt: unten zusätzliche Hinweise für Monterey.

- **Browser**: Auf Monterey aktuelles Chrome oder Firefox (Safari 16 reicht für Basics; Mikro und Diktat laufen auf Chrome am besten). Alles läuft lokal: `index.html` öffnen oder `python3 server.py 808X`, dann http://localhost:808X.
- **Mikrofon**: Im Browser in Systemeinstellungen → Datenschutz & Sicherheit erlauben; Diktat nutzt die Browser-Stimme.
- **Installierbar und offline**: Auf iPhone/Android Teilen → Zum Home-Bildschirm; auf Mac/PC als Offline-Seite. Kein Konto, keine Cloud.
- **WORKAROUND Ports**: Falls der Port belegt ist, ändern (`python3 server.py 8085`) oder die andere App schließen — der Trashcan Pack nutzt 8081–8098.

## Lizenz

**MIT © 2026 BoduareLabs** — vollständiger Text in [`LICENSE`](LICENSE).










<p align="center">BoduareLabs ©</p>
