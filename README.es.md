[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | **🇪🇸 Español** | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ LibriAudio

![LibriAudio: pega el texto, pulsa play, marcapáginas a salvo](docs/screenshot-libriaudio-es.png)

![Demo LibriAudio: importa, lee, marcapáginas, apagado — paso a paso](docs/demo-libriaudio-es.gif)

Web app, tu **estudio de audiolibros local**: pega un texto o importa un .txt, los capítulos se dividen solos, el TTS lee frase por frase con resaltado, el marcapáginas sigue donde estabas, apagado para dormirte. Todos los datos quedan en tu dispositivo. Funciona en **Mac, PC, iOS y Android**. ★ BoduareLabs ©.

## Funciones

- 📚 Biblioteca con barras de progreso, división de capítulos automática (encabezados multilingües)
- 🔊 TTS frase por frase con resaltado, marcapáginas persistente, velocidad 0.8–1.5×
- 🌙 Apagado programado (5–60 min), salto de capítulos, archivo CSV, búsqueda de texto completo
- 🌐 5 idiomas de interfaz, cero dependencias, instalable, 100% sin conexión

## Inicio rápido

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-LibriAudio.git
cd BoduareLabs-NEW-LibriAudio
```

1. Abre `index.html` (o `python3 server.py`).
2. + Libro: título, autor, pega el texto o importa un .txt — guarda.
3. Pulsa Continuar: escucha, pausa, el marcapáginas es automático.

## Privacidad

Todo queda en tu dispositivo (localStorage, texto en el navegador). La documentación interna está en italiano.

## Monterey en Mac Pro 2013 (Trashcan): TIPS y SOLUCIONES

Pensado para este Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon de 6 núcleos, 64 GB de RAM, doble AMD FirePro D500 — con macOS Monterey (12.x)**, el último macOS oficial para esta máquina. Catalina sigue siendo compatible: abajo hay notas adicionales para Monterey.

- **Navegador**: en Monterey usa Chrome o Firefox actualizados (Safari 16 vale para lo básico; micrófono y dictado van mejor en Chrome). Todo corre en local: abre `index.html` o `python3 server.py 808X` y ve a http://localhost:808X.
- **Micrófono**: concédelo al navegador en Ajustes del Sistema → Privacidad y Seguridad; el dictado usa la voz integrada del navegador.
- **Instalable y offline**: en iPhone/Android Compartir → Añadir a inicio; en Mac/PC funciona como página offline. Sin cuenta, sin nube.
- **WORKAROUND puertos**: si el puerto está ocupado cámbialo (`python3 server.py 8085`) o cierra la otra app — el Trashcan Pack usa 8081–8098.

## Licencia

**MIT © 2026 BoduareLabs** — texto completo en [`LICENSE`](LICENSE).










<p align="center">BoduareLabs ©</p>
