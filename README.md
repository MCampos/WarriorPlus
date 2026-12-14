# WarriorPlus — Lane Runner: Multiplier Gates

![HTML5 Canvas](https://img.shields.io/badge/HTML5-Canvas-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black)
![No dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)
![Deploy](https://img.shields.io/badge/deploy-GitHub%20Pages-222?logo=github)

A three-lane crowd runner in a single HTML file. Steer your squad through math gates (**+10**, **×2**, **−15**, **÷2**) to grow it, then hold the line as enemy blocks roll down the lanes. A bigger squad fires faster and hits harder, so every gate is a decision about the next fight.

**▶ Play it: [mcampos.github.io/WarriorPlus](https://mcampos.github.io/WarriorPlus/)**

## How to play

| Input | Action |
| --- | --- |
| Drag across the lanes (mouse or touch) | Steer the squad |
| `←` / `→` or `A` / `D` | Move one lane |
| Click / tap after a game over | Restart |

Pass through a gate to apply its operation to your squad. Your squad shoots automatically; each enemy block shows its remaining hit points. A block that crashes into the squad costs that many soldiers, and the run ends if the squad hits zero or any block reaches the bottom of the screen. Gates never take the squad below one. Your best score is kept for the session.

## Design notes

The fun is in the gate choices, so the game works hard to keep every board **winnable**:

- **Every lane gets a gate**, and at least one gate in each row is guaranteed to help.
- **No traps mid-fight.** While enemies are on screen, penalty gates (− and ÷) are swapped for small bonuses, so a single wrong step can't turn a fair fight into a lost one.
- **Enemy toughness is measured in seconds of fire**, not raw HP. Each enemy is sized against the squad's worst-case firepower, counting penalty gates that are already falling, and capped at a share of its travel time so there is always slack for dodging and grabbing gates.
- **Difficulty ramps on the clock**, not on squad size, so growing your squad is always rewarded.
- **Fire rate grows with squad size, then plateaus**; damage per bullet keeps scaling, and the squad fans out into up to five bullet streams.
- Squads and enemies are drawn as **crowds of soldiers**, with big numbers abbreviated so they stay readable inside the circles and blocks.
- The canvas is **HiDPI-aware** and resizes with the window.

## Run locally

No build step and no dependencies: open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

## Deployment

`.github/workflows/deploy-pages.yml` publishes `index.html` to GitHub Pages on every push to `main`. Pages must be enabled once by hand (**Settings → Pages → Source: GitHub Actions**); the workflow token can't create the site itself.

## Project layout

```
index.html                      the whole game: markup, styles and script
.github/workflows/deploy-pages.yml     GitHub Pages deploy
```
