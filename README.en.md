# World Crusher Demo App

*[Version française](README.md)*

A web app for running a **tabletop wargame campaign** with friends: a shared hex map, armies that move and fight, secret objectives, and turn-by-turn scores.

This is a **standalone demo**: a single `index.html`, no dependencies, no server. It opens on a fictional 4-player campaign already at turn 5. Everything you do is saved in your browser (localStorage), and the **↺ Réinitialiser** (reset) button restores the sample campaign. The interface is in French.

![Campaign map](captures/02-carte.jpg)

## Try it

- Online: [https://rgarbati-source.github.io/World-Crusher-App---DEMO/](https://rgarbati-source.github.io/World-Crusher-App---DEMO/) *(once GitHub Pages is enabled)*
- Locally: open `index.html` in a browser, or run `python3 -m http.server` in this folder and go to http://localhost:8000.

On first load you get three ways in:

1. **🎬 Visite guidée** (guided tour): 17 steps that walk through the app on a copy of the campaign.
2. **▶ Partie complète en accéléré** (fast-forward game): the app plays four full turns by itself, seen through each player's eyes in turn.
3. **Play**: pick a player (or dev mode, which can do everything) and move your armies.

## Features

| | |
|---|---|
| **Map** | Generated hex grid, 8 terrain types plus sea, regions with animated weather (rain, snow, storm, fog…). Zoom, pan, territory highlighting. |
| **Armies** | Faction tokens, movement range, passage rules (coasts, tunnels, citadels), one action per army per turn, undo. |
| **Battles** | Moving onto an enemy hex declares a battle. Battle assistant with animated dice (scenario, terrain features, secondary faction), 2v2 battles, full-screen mode for the gaming table. |
| **Objectives** | Secret hand of objective cards, drawn every 3 turns, assigned to each faction, targeted hexes highlighted on the map, automatic scoring. |
| **End of turn** | Guided summary, blocked until everything is played, recomputed turn order, new weather. |
| **Tracking** | Rankings, live titles, score chart, animated recap of a turn, log. |
| **Dev mode** | Simulation: step action by action or turn by turn, replay history, save test cases. |
| **Mobile** | Layout adapted to phones and tablets. |

| | |
|---|---|
| ![Objectives](captures/03-objectifs.jpg) | ![Battle mode](captures/06-mode-bataille.jpg) |
| ![Guided tour](captures/05-deplacement.jpg) | ![Mobile](captures/07-mobile.jpg) |

## Tech

- **One file** of HTML/CSS/JavaScript, no framework, no build step (about 400 KB).
- Map rendered with **SVG** (hexes, tokens, interaction) and **Canvas** (painted terrain, weather, clouds, animations).
- Terrain and miniatures are **drawn in code**: no external images.
- Campaign state is a single JSON object, updated by merging patches, with an undo stack.
- In the version my group uses, that state is **synced in real time** between players; the demo keeps it in the browser.

## How it was built

A personal project built **with AI (Claude)**, run like a product: I described what the group needed and the campaign rules, tested every version and made the calls; the AI wrote the code. About forty versions, driven by player feedback (movement rules, mandatory battles, objective cards, a guided tour for newcomers…).

## Deploy

**GitHub Pages**: push this folder to a repository, then *Settings › Pages › Deploy from a branch*, branch `main`, folder `/ (root)`. The URL will be `https://<user>.github.io/<repo>/`.

**Vercel**: *Add New › Project*, import the repository, preset *Other*, no build command.

## Notes

The world, factions, scenarios and map are fictional and generic, made for this demo. This project is not affiliated with any game publisher.
