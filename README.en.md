# ⚔️ World Crusher Demo App

*[Version française](README.md)*

**A wargame campaign map you can play right in your browser.**

### 👉 [Launch the demo](https://rgarbati-source.github.io/World-Crusher-App---DEMO/)

![Campaign map](captures/02-carte.jpg)

My friends and I play tabletop wargame campaigns. Keeping track of who held which territory took a spreadsheet and a lot of arguing. So I built this app, **with AI**, so the whole group can follow the campaign on one shared map.

## What you can do

- 🗺️ A **hex map** with regions, terrain types and animated weather
- 🛡️ **Armies** to move around: step onto enemy ground and a battle starts
- 🎲 **Battles** set up with animated dice, plus a full-screen mode for the gaming table
- 🃏 **Secret objectives**, scores, titles and an animated replay of each turn
- 📱 It all works on **mobile** too

## Try it

The demo opens on a fictional campaign already at **turn 5**. Start with **🎬 Visite guidée** (2-minute guided tour) or **▶ Partie complète en accéléré** (fast-forward game), or pick a player and play. The interface is in French.
Nothing is sent anywhere: everything stays in your browser, and **↺ Réinitialiser** resets the game.

| | |
|---|---|
| ![Objectives](captures/03-objectifs.jpg) | ![Battle mode](captures/06-mode-bataille.jpg) |

## How it was built

I ran it like a **product project**: I gathered what the group needed, wrote the rules, tested every version and made the calls. **Claude** (AI) wrote the code. About forty versions in all, shaped by player feedback.

Under the hood it's **a single HTML file** (JavaScript, SVG and Canvas), with no framework and no server. The map and the miniatures are drawn in code.

---
<sub>Fictional world, factions and map made for this demo. Not affiliated with any game publisher.</sub>
