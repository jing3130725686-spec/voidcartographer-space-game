# TEAM 2 （2队） PROGRESS — make.fun space game + bounty practice

PK review: **2026-12-13 13:30** vs Team 1 (Handan / Bilibili 剧情MV).
Earning is optional; effort and quality are the point. Legal entries only.

## Bounty verified from the page itself (2026-12-06)

Source: https://make.fun/bounty/best-space-exploration-game-20261204-1200
and its requirements API.

- **$175 USDC** escrowed on Solana, **50 paid places**: 1st $35, 2nd $20,
  3rd $14, 4th $11, 5th $7, 6–7th $5, 8–10th $4, 11–14th $3, 15–32nd $2,
  33–50th $1.
- **Deadline: 2026-12-07 12:00 UTC (20:00 Beijing).** Entries open 72 hours.
- Build a complete, original space-exploration game that plays **offline in a
  desktop browser from static files, no network requests**, keyboard + mouse.
- Screenshots must show: a ship/rover on a space map, planets/sites worth
  reaching, a resource figure, and a log of what was found.
- **Judging: an AI judge compares entries two at a time by their screenshots
  and an outline of their source; rank = how often it picks the entry.**
  Top-10 games are playable on makefun.gg. → Screenshots carry the score.
- Deliverables: public GitHub repo (own account, created after the competition
  opened, OSI-approved license) with `main.ts` (Node 22) at root,
  `vendor/makefun-game.ts` copied from the kit unchanged, `game/index.html`
  (+ everything it loads under `game/`), 3–4 screenshots under `screenshots/`
  (real renders, ≤256 KiB each per kit convention), and the AI coding-agent
  **transcripts** of the sessions that built it (bundle via the kit CLI;
  secrets/personal details redacted by the bundler).
- Entry is signed by a Solana wallet on the account; that wallet is the payout
  wallet. Claiming needs the tax-residency clearance (US persons file W-9).
- Limits: ≤10 submissions/day, ≤20 total; last submission before the deadline
  is the final entry unless an earlier one is picked.
- Prerequisites: Node.js ≥22.18 (this machine: v24.22.1 ✓), desktop browser
  for play-testing/screenshots, Playwright MCP recommended (not required).

## Built (2026-12-06)

**VOIDCARTOGRAPHER — Chart the Silent Reach** (`game/index.html`, ~49.5 KB,
single file, no assets/CDN/network):

- Exploration loop: fly a 5,400×5,400 sector, hold-to-scan 14 original named
  worlds (each with kind + lore line), samples + survey-bounty credits,
  discovery log panel, objective banner with nearest-signal distance,
  off-screen objective arrow, live star-chart minimap.
- Resource management: fuel (thrust/boost burn, fuel cells, station refuel,
  rescue tow for 150¢), hull (asteroids, nebula radiation, drone rams),
  energy for the laser.
- Hazards & combat: 110 drifting asteroids, 3 radiation nebulae, rogue
  survey-drones that hunt you as your chart grows; mouse/J/touch laser.
- Progression: 2 waystations with refuel/repair + 4 upgrade tracks × 3 levels
  (engine, scanner, tank, plating); win = 14/14 charted + return home;
  lose = hull zero or stranded broke; score + timer.
- States: menu (how-to-play), playing, paused, docked shop, win, game over,
  restart. Keyboard + mouse + touch joystick/buttons.
- Presentation: 3-layer parallax starfield, procedural nebulae, gradient
  planets with craters/bands/rings and charted check-rings, scan beam +
  progress ring, particle trails/explosions, screen shake, low-fuel vignette,
  WebAudio oscillator SFX with mute.
- Deterministic screenshot staging: `?shot=1..4` (menu / expedition HUD+log /
  scanning ringed giant / docked shop), scenes frozen for capture;
  `?autostart=1` skips the menu.

Also: `main.ts` hand-in program (copies `game/` + `screenshots/` to
`$MAKEFUN_OUTPUT_DIR`, validates screenshot count/size, writes `dossier.json`;
uses `vendor/makefun-game.ts` `buildDossier` when the kit file is present,
local fallback otherwise), `LICENSE` (MIT), `README.md` with controls, layout
and AI-assisted-creation disclosure, `screenshots/README.md` capture guide.

## Tests run

- `node --check` on extracted JS: syntax OK. No external URLs in the game.
- Headless DOM/canvas-stub harness: all 4 staging scenes + autostart stepped
  900 frames each (≈15 s of game time) with **zero JS errors**; HUD/log/objective
  state verified per scene (charted counts, scan target, dock).
- Local HTTP serve: `GET /index.html` → 200, 49,553 bytes.
- `main.ts` dry run on a copy with 4 placeholder PNGs: copied game+screenshots,
  wrote dossier.json, printed file/byte counts. (Placeholders were test-only,
  not kept in the entry.)
- Not yet done: real-browser play-test + real screenshots (no Chrome/Chromium
  on this VM; parent agent's live browser or user's desktop can capture the
  `?shot=1..4` scenes), kit `vendor/makefun-game.ts`, transcript bundle.

## Submission checklist — needs the user (nothing done yet)

1. **make.fun account** — sign up / sign in (GitHub, Google, or Solana wallet).
   The agent must not create accounts without the user.
2. **Download the kit** for this bounty from the account → copy
   `vendor/makefun-game.ts` unchanged into this repo; re-run
   `MAKEFUN_OUTPUT_DIR=out node main.ts` and the kit's check command.
3. **Public GitHub repo** under the user's own account (created after the
   competition opened — i.e. now), OSI license already in place; push this
   directory; note repo URL + full commit SHA. If the repo owner differs from
   the make.fun account's linked GitHub login, add `.makefun/owner.json`
   naming the account wallet.
4. **Screenshots** — capture `?shot=1..4` at desktop size, ≤256 KiB each,
   into `screenshots/`; commit them (judged pictures must match the commit).
5. **Transcript bundle** — kit CLI `bundle` over the sessions that built the
   game (parent + subagent sessions), with personal details redacted via
   `--redact`; run its check before submitting.
6. **Solana wallet** on the account (link or add by signature) — it signs the
   entry and receives any prize. User decides wallet custody; never share the
   keypair/seed with anyone, including the agent.
7. **Submit** before **2026-12-07 20:00 Beijing** (≤10/day; last one counts).
8. **If placed: claim** — pass the tax-residency clearance personally
   (US tax resident → W-9), claim USDC to the wallet, and decide the
   compliant path for holding/converting it (mainland-China virtual-currency
   exchange restrictions apply; do not use grey channels).

## Team 2 week plan (to PK review 2026-12-13 13:30)

- **Dec 6 (today):** game built + tested locally ✓; user reviews, decides on
  account/GitHub/wallet steps above.
- **Dec 7:** capture screenshots, kit vendor file + bundle, push repo, submit
  before 20:00 Beijing; screenshot the entry page as PK evidence.
- **Dec 8:** results/feed check; write up what the judge rewarded (screenshot
  composition lessons). Optional second practice entry (below).
- **Dec 9–10:** polish pass if a follow-up game bounty is open (reuse engine:
  new theme in a day), or start the Twilio voice-NPC prototype.
- **Dec 11–12:** prepare next entry + demo assets; keep a daily log here.
- **Dec 13 13:30:** PK review — present entry, ranking/prize if any, lessons,
  and the pipeline of prepared entries. Effort/quality evidence: this file,
  commit history, screenshots, transcripts.

## Next legitimate entries to prepare within the week

1. **make.fun rolling game/tool bounties** (same pipeline, ~1 day each):
   the platform posts new briefs constantly (e.g. the 4KB Python checkers
   engine, $250, closed Dec 8 04:00 UTC — a stretch goal only if time allows;
   otherwise the next "best X game" brief). Reuse: canvas engine, staging
   screenshots, main.ts, bundle flow. Avoid coin-prediction/trading/launch
   topics and paid-entry bounties.
2. **Twilio Voice AI Hackathon (Devpost)** — $30,000 total, deadline
   2027-01-25, online/free; "voice-first NPC" track fits the 敬礼狗 juan
   persona. Within this week: prototype the phone-NPC dialogue + demo script;
   needs user's Twilio account and a small phone-number budget later.
3. **Bilibili AI 创造公开赛 S2** (longer horizon, overlaps Team 1's platform):
   a runnable interactive product (e.g. the short-drama workbench) with a
   ≥1-minute landscape demo; unpublished-before-entry and Bilibili-exclusive
   rules mean planning the reveal carefully. This week: scope + prototype only.

All entries: legal, original, no multi-account farming, no ToS violations,
prizes claimed only through the user's own identity/wallet/tax steps.

## Redesign + submission prep (2026-12-06, user: 游戏别呆板)

Reworked per user direction — no longer a scan-only space game:

- **Space overworld**: fly the Lantern between 14 rarity-tiered worlds
  (Common→Legendary bounties), scanning, fuel/hull, stations/upgrades,
  random cosmic events, roguelite boons (choose 1 of 3 at 4/8/12 worlds),
  6-relic codex, achievements, discovery-chain lore, and the **Sector
  Warden** elite boss drone (health bar, strafing, spread-shot bolts).
- **Planet副本 (land with L)**: side-scrolling platformer expeditions with a
  cute astronaut cartographer — run/jump with coyote time, jump buffering and
  variable jump height, squash-and-stretch, springs, moving platforms,
  spikes/lava, stompable foes (walker/hopper/slider/floater), star shards,
  checkpoints, hearts, progress ribbon, parallax themed backgrounds.
  Four featured story chapters with distinct mechanics:
  Sylvaris grass canopy (springs/hoppers), Glaciem ice cathedral (slippery
  physics + lift), Pyrrhos lava rivers (low gravity, timed lava fountains,
  moving platforms over lava), Dunmore blank arches (switches + locked doors).
  Other worlds are landable survey expeditions with themed variants.
- **Story**: the star chart shattered into 4 Star Cores; chapter cards +
  dialogue with the ship AI LANTERN on landing/completion; win = 4 cores
  returned to the home beacon. BGM pentatonic plucks (N), SFX, touch controls
  in both modes, pause/help in menu.

### Screenshots (real renders, Playwright Chromium, 1280×720, all ≤256 KiB)
- shot1.png menu over ringed Ostara + Warden silhouette (254,059 B)
- shot2.png space flight vs Sector Warden: ship, planet, HUD resources,
  star chart, discovery log, achievement toast (152,784 B)
- shot3.png Sylvaris canopy platforming + chapter card + dialogue (173,244 B)
- shot4.png Pyrrhos lava expedition, fountain erupting + dialogue (170,960 B)
Visually verified: ship/map, planets, resource figures and discovery log are
visible (shot2), plus both gameplay modes across the set.

### Tests
- `node --check` on extracted JS: OK. Game ~99 KB single file, no network.
- Playwright real-browser smoke: space thrust/fire; landed on all 4 featured
  worlds, advanced dialogue, ran/jumped ~3 s each, collected shards, hearts
  intact, **zero console/page errors**.

### GitHub submission status
- Connector verified: create_repository / push_files / create_or_update_file
  exist, account jing3130725686-spec connected.
- **Blocker**: create_repository returned
  `403 Resource not accessible by integration` — the GitHub App installation
  does not grant repository creation (user has not selected/granted repos).
  Fix: user installs/authorizes the Muse GitHub App with repository access
  (https://github.com/apps/meta-muse-ai/installations/new), or creates the
  public repo `voidcartographer-space-game` themselves; then agent can push
  (note: connector push_files is text-oriented — binary screenshots are safest
  via git push).
- Ready-to-push local git repo committed here (main, commit 493d6a6) and a
  source bundle at `~/workspace/competitions/voidcartographer-space-game.zip`
  (the bounty also accepts a source bundle instead of a GitHub repo).

### Still needs the user (account-only steps)
1. make.fun account sign-in (GitHub/Google/Solana wallet) — agent must not
   create accounts.
2. Download the bounty kit from the account → copy `vendor/makefun-game.ts`
   unchanged into the repo; run kit check + `MAKEFUN_OUTPUT_DIR=out node main.ts`.
3. Bundle AI session transcripts with the kit CLI (`bundle`, `--redact`).
4. GitHub: grant App repo access or create public repo, push, note URL + SHA
   (or submit the source bundle).
5. Link Solana wallet (signs entry + receives prize; never share seed).
6. Submit before **2026-12-07 20:00 Beijing**; claim needs personal
   tax-residency clearance.

### Kit execution (2026-12-06, user consented to download + check)
- Kit downloaded from https://make.fun/c/best-space-exploration-game-20261204-1200/kit
  (level 131); tarball sha256 matched response header; all 24 kit files
  hash-verified against kit.json. Kit kept in kit/ (gitignored).
- vendor/makefun-game.ts copied verbatim (sha256 dc671875...).
- Fixed main.ts to call buildDossier(out, caps) as the starter does;
  removed screenshots/README.md (screenshots/ must hold only images);
  LICENSE now declares SPDX-License-Identifier: MIT.
- main.ts local run: dossier.json written OK (1.1 MB, 4 screenshots).
- bundle --dry-run: found 7 Muse app sessions (parent + subagents),
  redaction counts reported; usage rows not yet attached and run-record
  declarations incomplete — final bundle must be made by the top-level
  agent after subagents finish.
- kit check at e210f6c: competition_open/snapshot/license_osi/entrypoint
  PASS; only failure transcripts_present (no bundle passed yet);
  repo_public/repo_owner/repo_created_after_open/commit_in_repo are
  submission-time checks (GitHub repo still blocked on App permission).
- No wallet/keypair created, nothing signed, nothing submitted.
