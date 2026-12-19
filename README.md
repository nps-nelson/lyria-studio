# Lyria Studio 🎵

**Lyria Studio** est une application web moderne d'écriture de chansons assistée par IA, conçue pour les auteurs-compositeurs, paroliers, rappeurs et beatmakers.

🌐 **Démo en ligne (GitHub Pages)** : https://nps-nelson.github.io/lyria-studio/

## ✨ Fonctionnalités

- **Éditeur structuré par sections** : Intro, Couplet, Pré-refrain, Refrain, Pont, Outro, Drop/Solo et Ad-lib — réorganisables, duplicables et codés par couleur.
- **Analyse poétique en temps réel** :
  - Compteur de mots, vers, syllabes (analyseur syllabique français intégré) et estimation de durée selon le BPM.
  - Détection visuelle automatique des schémas de rimes (AABB, ABAB, ABBA, rimes croisées/plates).
- **Assistant IA d'écriture (Mode Studio Local + API optionnelle)** :
  - Fonctionne **100 % hors ligne sans clé API** grâce au moteur créatif intégré (genres Pop, Rap/Trap, R&B, Afrobeat, Rock, Électro, Folk, Zouk/Kompa, Drill).
  - Génération de chansons complètes, de sections ciblées, de titres et de métaphores.
  - Option de connexion directe à **Gemini** ou **OpenAI** avec votre propre clé API (stockée localement dans votre navigateur uniquement).
- **Dictionnaire de rimes intelligent** : Recherche par mot ou terminaison sonore (français & anglais) avec tri par richesse de rime et insertion directe en un clic.
- **Studio Audio intégré (Web Audio API)** :
  - **Métronome précis** (60 à 180 BPM, 4/4, 3/4, 6/8, fonction Tap Tempo).
  - **Synthétiseur de progressions d'accords** (Pad ambiant, Piano doux, Guitare pluck) pour poser vos toplines et flows en boucle.
  - **Dictaphone vocal** (MediaRecorder) pour capturer une mélodie à la volée.
- **Mode Scène / Prompteur** : Affichage plein écran épuré avec défilement automatique réglable.
- **Gestion de bibliothèque & Exports** :
  - Sauvegarde automatique dans `localStorage` (plusieurs projets, statuts, métadonnées).
  - Export en **TXT**, **Markdown**, **PDF / Impression**, copie presse-papiers, et **sauvegarde / import JSON**.

## 🚀 Utilisation locale

Aucune installation ni compilation requise. Ouvrez simplement `index.html` dans un navigateur moderne (ou lancez un petit serveur HTTP local pour activer le manifeste PWA et le micro).

```bash
python3 -m http.server 8000
```

Puis visitez `http://localhost:8000`.

## 🛠️ Technologies

- HTML5 sémantique & CSS3 moderne (Glassmorphism, Design System sombre, Responsive Mobile)
- JavaScript ES6+ Vanilla (sans dépendances lourdes)
- Web Audio API & MediaRecorder API
- Stockage local `localStorage` & Manifeste PWA

## 📄 Licence

Projet libre d'utilisation et de personnalisation.
