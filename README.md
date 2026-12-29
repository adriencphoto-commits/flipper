# Flipper Leblond Bros

Un flipper en taille réelle, en réalité augmentée (Meta Quest), ou à jouer sur téléphone et ordinateur.

**Jouer : https://adriencphoto-commits.github.io/flipper/**

- Dix tables tirées des lieux et des duos du jeu de ping-pong Leblond Bros
- Premier à trois points

`index.html` est le jeu complet, en une seule page. Moteur 3D Babylon.js chargé depuis jsDelivr.

Sons du dossier `sons/` créés avec ElevenLabs (elevenlabs.io), offre gratuite, usage non commercial.

## Interface commune

Les menus suivent la même feuille de style dans tous les jeux Ludaro (index.html, sous « INTERFACE LUDARO »). L'original est dans le dépôt `ludaro`, `commun/interface.css`. Ici, on ne règle que les couleurs, avec les variables `--ui-*`.

## Espagnol

Les sources restent en français. `langue.json` donne l'espagnol de chaque texte et `langue.py` fabrique la page bilingue (mode d'emploi en tête du fichier). Après un changement dans `index.html` : `python3 langue.py index.html langue.json`.
