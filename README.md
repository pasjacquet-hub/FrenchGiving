# FrenchGiving — Père Noël Secret

Application web statique (HTML / CSS / JavaScript sans dépendance) pour un tirage de Père Noël Secret.

## Fonctionnalités
- Fond bleuté et mur des participants en cartes 3D pivotantes sur l'axe horizontal (`rotateX(180deg)`).
- Illustration SVG rétro inspirée des Crados des années 90 au dos de chaque carte.
- Roue animée en Canvas : les participants déjà tirés restent affichés (en grisé) mais ne peuvent plus être sélectionnés.
- Logique anti-impasse pour le dernier tirage et sauvegarde automatique dans le navigateur (`localStorage`).
- Panneau d'administration pour modifier la liste des participants ou réinitialiser les tirages.

## Déploiement sur GitHub / Vercel
1. Envoyez `index.html`, `README.md` et `.gitignore` dans votre dépôt GitHub.
2. Activez **GitHub Pages** (Settings → Pages → branche `main`) ou connectez le dépôt à **Vercel**.
