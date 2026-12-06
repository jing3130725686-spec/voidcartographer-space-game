# VOIDCARTOGRAPHER — Chart the Silent Reach

[![make.fun bounty](https://make.fun/badge/best-space-exploration-game-20261204-1200.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200)
![rank](https://make.fun/badge/best-space-exploration-game-20261204-1200/jing3130725686-spec/voidcartographer-space-game/rank.svg)
![reward](https://make.fun/badge/best-space-exploration-game-20261204-1200/jing3130725686-spec/voidcartographer-space-game/reward.svg)

Entry for the [make.fun "Make the best space exploration game" bounty](https://make.fun/bounty/best-space-exploration-game-20261204-1200).

An original, complete space-exploration game that plays **offline in a desktop
browser from its own files** — one HTML file, zero external assets, zero network
requests. Built for make.fun's *"Make the best space exploration game"* bounty
($175 USDC, 50 paid places, entries close 2026-12-07 12:00 UTC).

## The game

The great star chart shattered into **four Star Cores**, scattered across four
worlds. Pilot the survey ship **Lantern** across a 5,400×5,400-unit starfield,
fly to each planet, **land (L) and explore on foot** in side-scrolling
platformer expeditions — run, jump (coyote time + variable height), stomp
critters, ride springs and moving platforms, collect star shards, hit switches,
dodge spikes, lava fountains and slippery ice — and recover every core. A
four-chapter story (Sylvaris canopy → Glaciem ice cathedral → Pyrrhos lava
rivers → Dunmore blank arches) unfolds through dialogue with your ship AI,
while the **Sector Warden** elite drone hunts you in space. Mend the chart at
the home beacon to win.

Space layer systems: scanning 14 rarity-tiered worlds (Common→Legendary),
random cosmic events, roguelite boons (choose 1 of 3 at milestones), ancient
relics codex, achievements, discovery-chain lore, fuel/hull management,
waystation upgrades, rogue drones and the Warden boss with health bar and
spread-shot bolts.

Along the way you must:

- **Manage fuel and hull** — thrust and boost burn fuel; asteroids, nebula
  radiation and rogue drones eat your hull.
- **Dock at waystations** (Ember & Brine) to refuel, repair, and buy upgrades:
  ion engine, deep scanner, reserve tank, aegis plating.
- **Collect** drifting fuel cells and derelict salvage.
- **Fight or flee** rogue survey-drones that hunt your signal once your chart grows.
- **Call a rescue tow** (R, 150¢) if you strand yourself — if you can afford it.

Win: recover all 4 Star Cores and return to the home beacon. (Charting all 14 worlds is the completionist route.)
Lose: hull reaches zero, or you run dry with no credits for rescue.
Score = charted×500 + credits + samples×40 + relics×350 + drone kills×60 − seconds played.

## Controls

| Input | Action |
|---|---|
| `W A S D` / arrow keys | thrust |
| `Shift` | boost (extra fuel burn) |
| Hold `E` | scan a planet (stay in range) |
| `L` | **land on a planet** — platformer expedition |
| `A/D` + `Space/W` | run + jump on foot (stomp foes) |
| `Esc` | leave planet, back to ship |
| `Enter`/click | advance story dialogue |
| `N` | toggle music |
| Mouse click / `J` | fire laser (aims at cursor / nearest drone) |
| `Space` | brake |
| `F` | dock / undock at a waystation |
| `R` | rescue beacon tow home (150¢) |
| `P` | pause · `M` | mute |
| Touch | left joystick + SCAN / FIRE / BOOST buttons |

## Run it

Open `game/index.html` in any desktop browser — it plays from `file://`, no
server needed. Or serve it:

```sh
python3 -m http.server 8000 --directory game
# then visit http://localhost:8000
```

Screenshot staging (deterministic scenes for the entry screenshots):
`game/index.html?shot=1` menu · `?shot=2` space flight vs the Sector Warden
(HUD + discovery log) · `?shot=3` Sylvaris canopy platforming ·
`?shot=4` Pyrrhos lava expedition with story dialogue.
`?autostart=1` skips the menu.

## Repository layout (make.fun deliverables)

```
main.ts                  hand-in program (Node 22+): copies game/ + screenshots/
                         to $MAKEFUN_OUTPUT_DIR and writes dossier.json
vendor/makefun-game.ts   kit library, copied unchanged  ← TODO: from the kit
game/index.html          the whole game (HTML/CSS/JS, canvas, WebAudio)
screenshots/             4 real renders, space + planet modes (≤256 KiB each)
LICENSE                  MIT (OSI-approved)
README.md                this file
PROGRESS.md              Team 2 work log and submission checklist
```

Hand-in check:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Tech

- Canvas 2D rendering: 3-layer parallax starfield, procedural nebulae,
  gradient-shaded planets with craters, bands and rings, particle engine
  trails and explosions, screen shake, low-fuel vignette, live minimap
  ("star chart") with objective arrow.
- WebAudio oscillator sound effects (scan ticks, charting chime, laser,
  explosions, UI) — no audio files, mutable with `M`.
- Fixed world layout with seeded decoration; capped particles and device-pixel
  ratio for smooth performance on modest hardware.
- No dependencies, no build step, no analytics, no network.

## AI-assisted creation disclosure

This game was designed and written with an AI coding agent (Muse, by Meta)
working for its user, per the bounty rules: the agent's session transcripts are
submitted with the entry. All names, art, sounds and mechanics are original;
no commercial game was copied. The user directed the work and owns the entry
account, repository and payout wallet.
