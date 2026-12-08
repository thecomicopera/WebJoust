l# The Royal Tilt — Medieval Jousting Game

A single-page, zero-dependency HTML5 Canvas medieval European jousting game built with vanilla ES modules and designed for instant deployment on **GitHub Pages**.

## Features

- **Authentic Medieval Jousting Mechanics**:
  - 3-course bouts (*à plaisance*) with sudden-death tie-breaker (*Course of Honor*).
  - **Chivalric Scorecard (The Cheque)**:
    - **Helm Strike**: 2 pts
    - **Shield / Torso Strike**: 1 pt
    - **Broken / Shattered Lance**: +2 bonus pts
    - **Unhorsing**: +3 bonus pts & instant bout victory
    - **Tilt Barrier Foul**: -1 pt
  - **Active Charge Controls**: Spur your destrier on the gallop cadence, aim your lance at the Helm, Shield, or Torso (via mouse/touch, `W`/`S`, `↑`/`↓`, or UI buttons), toggle your Shield Guard (`A`/`D`, `←`/`→`), and couch your lance in the strike window (`Space` or click).
- **Progression System**:
  - Climb 5 chivalric ranks from **Squire** to **Grand Marshal** by earning **Renown**.
  - Earn **Gold Florins** to purchase and equip tiered **Lances**, **Plate Armor & Helms**, **Heraldic Shields**, and **Warhorses (Destriers)** in the Armory—each visually reflected on your knight in the arena.
  - Customize your knight's **Name**, **Shield Crest**, and **House Colors** in the College of Arms.
  - Challenge 5 escalating tournament tiers from the *Village Fair* to the *King's Crown Championship*.
- **Zero-Asset Procedural Audio**: Synthesized horns, hoofbeats, steel clangs, and wood shatters via Web Audio API with a mute toggle.

## Deploying to GitHub Pages

This project uses static relative paths (`./styles.css`, `./src/game.js`) and includes `.nojekyll`, requiring no build step:

1. Push this repository to GitHub.
2. Open **Settings → Pages** in your repository.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**, select your main branch and `/ (root)`, and click **Save**.
4. Your playable jousting game will be live at `https://<your-username>.github.io/<repo-name>/`.
