# Aether Flight

Simulateur de vol temps réel — 6 appareils, 111 missions, vol libre, bombardement.
Le jeu est un seul fichier HTML auto-suffisant (Three.js + modèles GLB embarqués),
publié aussi en `.exe` (Electron) et en `.apk` (WebView Android).

## Téléchargements

| Plateforme | Fichier |
|---|---|
| Windows x64 | [AetherFlight-1.2.exe](https://github.com/Yanyan713/aether-flight/releases/latest/download/AetherFlight-1.2.exe) |
| Android 6+ | [AetherFlight.apk](https://github.com/Yanyan713/aether-flight/releases/latest/download/AetherFlight.apk) |

Page de téléchargement : https://yanyan713.github.io/aether-flight/

## Contenu

- 6 avions : C208, LJ45, CRJ, F-16, A-10, F-35
- 111 missions (7 chapitres) + vol libre / sandbox
- Train d'atterrissage, freins, aérofreins, bombes (F-16 / A-10)
- HUD type KSP, écran de commandes, compteur FPS optionnel
- Version mobile : joystick tactile activé par défaut

## Installer l'APK

1. Télécharger `AetherFlight.apk`
2. Autoriser l'installation d'applications inconnues
3. Lancer en mode paysage

L'APK est signé avec une clé locale (non Play Store) : Play Protect peut afficher
un avertissement, il est sans conséquence.

## Structure du dépôt

- `index.html` — page de téléchargement (GitHub Pages)
- `assets/` — logo
- `android/` — projet Android minimal (WebView + serveur d'assets local)
- `desktop/` — projet Electron utilisé pour produire l'exe
