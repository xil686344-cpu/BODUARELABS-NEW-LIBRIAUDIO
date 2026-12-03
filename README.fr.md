[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | **🇫🇷 Français** | [🇩🇪 Deutsch](README.de.md)

# ★ LibriAudio

![LibriAudio : collez le texte, touchez lecture, marque-page sauf](docs/screenshot-libriaudio-fr.png)

![Démo LibriAudio : importez, lisez, marque-page, arrêt — pas à pas](docs/demo-libriaudio-fr.gif)

Web app, votre **studio de livres audio local** : collez un texte ou importez un .txt, les chapitres se découpent seuls, le TTS lit phrase par phrase avec surlignage, le marque-page reprend où vous étiez, arrêt programmé pour s’endormir. Toutes les données restent sur votre appareil. Fonctionne sur **Mac, PC, iOS et Android**. ★ BoduareLabs ©.

## Fonctionnalités

- 📚 Bibliothèque avec barres de progression, découpe auto des chapitres (titres multilingues)
- 🔊 TTS phrase par phrase avec surlignage, marque-page persistant, vitesse 0,8–1,5×
- 🌙 Arrêt programmé (5–60 min), saut de chapitres, archive CSV, recherche plein texte
- 🌐 5 langues d’interface, zéro dépendance, installable, 100 % hors ligne

## Démarrage rapide

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-LibriAudio.git
cd BoduareLabs-NEW-LibriAudio
```

1. Ouvrez `index.html` (ou `python3 server.py`).
2. + Livre : titre, auteur, collez le texte ou importez un .txt — sauvegardez.
3. Touchez Reprendre : écoutez, pause, le marque-page est automatique.

## Confidentialité

Tout reste sur votre appareil (localStorage, texte dans le navigateur). La documentation interne est en italien.

## Monterey sur Mac Pro 2013 (Trashcan) : TIPS et SOLUTIONS

Pensé pour ce Mac : **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon 6 cœurs, 64 Go de RAM, double AMD FirePro D500 — sous macOS Monterey (12.x)**, le dernier macOS officiel pour cette machine. Catalina reste pris en charge : ci-dessous des notes pour Monterey.

- **Navigateur** : sur Monterey, Chrome ou Firefox à jour (Safari 16 suffit pour la base ; micro et dictée marchent mieux sur Chrome). Tout tourne en local : ouvre `index.html` ou `python3 server.py 808X`, puis http://localhost:808X.
- **Micro** : autorise-le pour le navigateur dans Réglages Système → Confidentialité et Sécurité ; la dictée utilise la voix intégrée du navigateur.
- **Installable et hors-ligne** : sur iPhone/Android Partager → Ajouter à l'accueil ; sur Mac/PC, page hors-ligne. Sans compte, sans cloud.
- **WORKAROUND ports** : si le port est pris, change-le (`python3 server.py 8085`) ou quitte l'autre app — le Trashcan Pack utilise 8081–8098.

## Licence

**MIT © 2026 BoduareLabs** — texte complet dans [`LICENSE`](LICENSE).










<p align="center">BoduareLabs ©</p>
