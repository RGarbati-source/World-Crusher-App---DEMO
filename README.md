# ⚔️ World Crusher Demo App

*[English version](README.en.md)*

**Une carte de campagne pour wargame, jouable directement dans le navigateur.**

### 👉 [Lancer la démo](https://rgarbati-source.github.io/World-Crusher-App---DEMO/)

![Carte de campagne](captures/02-carte.jpg)

Avec mes amis, on joue des campagnes de wargame sur figurines. Pour savoir qui tient quel territoire, on avait un tableur et beaucoup de discussions. J'ai donc construit cette app, **avec l'IA**, pour que tout le monde suive la campagne sur la même carte.

## Ce qu'on y fait

- 🗺️ Une **carte en hexagones** avec ses régions, ses terrains et une météo animée
- 🛡️ Des **armées** à déplacer : arriver chez l'adversaire déclenche une bataille
- 🎲 Des **batailles** préparées avec des dés animés, puis un mode plein écran pour la table de jeu
- 🃏 Des **objectifs secrets**, des scores, des titres et un récap animé de chaque tour
- 📱 Le tout fonctionne aussi sur **téléphone**

## Pour la découvrir

La démo s'ouvre sur une campagne fictive déjà au **tour 5**. Commencez par **🎬 Visite guidée** (2 minutes) ou **▶ Partie complète en accéléré**, ou choisissez un joueur et jouez.
Rien n'est envoyé : tout reste dans votre navigateur, et **↺ Réinitialiser** remet la partie à zéro.

| | |
|---|---|
| ![Objectifs](captures/03-objectifs.jpg) | ![Mode bataille](captures/06-mode-bataille.jpg) |

## Comment elle a été faite

Je l'ai menée comme un **projet produit** : je recueillais les besoins du groupe, je rédigeais les règles, je testais chaque version et je tranchais les choix. **Claude** (IA) écrivait le code. Au total, une quarantaine de versions, guidées par les retours des joueurs.

Côté technique, c'est **un seul fichier HTML** (JavaScript, SVG et Canvas), sans framework ni serveur. La carte et les figurines sont dessinées en code.

---
<sub>Univers, factions et carte fictifs créés pour cette démo. Projet non affilié à un éditeur de jeu.</sub>
