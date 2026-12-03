# World Crusher Demo App

*[English version](README.en.md)*

Application web pour suivre une **campagne de wargame sur figurines** entre amis : une carte hexagonale partagée, des armées qui se déplacent et se battent, des objectifs secrets, des scores tour après tour.

Cette version est une **démo autonome** : un seul fichier `index.html`, aucune dépendance, aucun serveur. Elle s’ouvre sur une campagne fictive à 4 joueurs déjà avancée au tour 5. Tout ce que vous faites est enregistré dans votre navigateur (localStorage), et le bouton **↺ Réinitialiser** remet la campagne d’exemple.

![Carte de campagne](captures/02-carte.jpg)

## Essayer

- En ligne : [https://rgarbati-source.github.io/World-Crusher-App---DEMO/](https://rgarbati-source.github.io/World-Crusher-App---DEMO/) *(une fois GitHub Pages activé)*
- En local : ouvrez `index.html` dans un navigateur, ou lancez `python3 -m http.server` dans ce dossier puis allez sur http://localhost:8000.

À l’ouverture, trois entrées possibles :

1. **🎬 Visite guidée** : 17 étapes qui présentent l’application sur une copie de la campagne.
2. **▶ Partie complète en accéléré** : l’application joue elle-même quatre tours complets, vus par chaque joueur tour à tour.
3. **Jouer** : choisissez un joueur (ou le mode dev, qui a tous les droits) et déplacez vos armées.

## Ce que fait l’application

| | |
|---|---|
| **Carte** | Grille hexagonale générée, 8 types de terrain + mer, régions avec météo animée (pluie, neige, orage, brouillard…). Zoom, déplacement, surbrillance des territoires. |
| **Armées** | Pions par faction, portée de déplacement, règles de passage (rivages, tunnels, citadelles), une action par armée et par tour, annulation. |
| **Batailles** | Arriver sur une case adverse déclare une bataille. Assistant de bataille avec dés animés (scénario, décors, faction secondaire), batailles à 2 contre 2, mode plein écran pour la table de jeu. |
| **Objectifs** | Main secrète de cartes Objectif, tirage tous les 3 tours, attribution à chaque faction, cases visées éclairées sur la carte, décompte automatique. |
| **Fin du tour** | Bilan guidé, blocage tant que tout n’est pas joué, ordre de jeu recalculé, nouvelle météo. |
| **Suivi** | Classement, titres calculés en direct, courbe des scores, récap animé d’un tour, journal. |
| **Mode dev** | Simulation : avancer action par action ou tour par tour, rejouer l’historique, enregistrer des cas de test. |
| **Mobile** | Interface adaptée au téléphone et à la tablette. |

| | |
|---|---|
| ![Objectifs](captures/03-objectifs.jpg) | ![Mode bataille](captures/06-mode-bataille.jpg) |
| ![Visite guidée](captures/05-deplacement.jpg) | ![Mobile](captures/07-mobile.jpg) |

## Technique

- **Un seul fichier** HTML/CSS/JavaScript, sans framework ni étape de build (environ 400 Ko).
- Rendu de la carte en **SVG** (cases, pions, interactions) et **Canvas** (terrain peint, météo, nuages, animations).
- Terrain et figurines **dessinés en code** : aucune image externe.
- État de la campagne en un seul objet JSON, mises à jour par fusion de correctifs, pile d’annulation.
- Dans la version utilisée par mon groupe, cet état est **synchronisé en temps réel** entre les joueurs ; la démo le garde dans le navigateur.

## Comment elle a été faite

Projet personnel construit **avec l’IA (Claude)** en mode produit : je décrivais les besoins du groupe et les règles de campagne, je testais à chaque version et je tranchais les choix ; l’IA écrivait le code. Une quarantaine de versions, guidées par les retours des joueurs (règles de déplacement, batailles obligatoires, cartes Objectif, visite guidée pour les nouveaux venus…).

## Mettre en ligne

**GitHub Pages** : poussez ce dossier sur un dépôt, puis *Settings › Pages › Deploy from a branch*, branche `main`, dossier `/ (root)`. L’adresse sera `https://<utilisateur>.github.io/<dépôt>/`.

**Vercel** : *Add New › Project*, importez le dépôt, préréglage *Other*, sans commande de build. C’est tout.

## Mentions

Univers, factions, scénarios et carte sont fictifs et génériques, créés pour cette démo. Ce projet n’est affilié à aucun éditeur de jeu.
