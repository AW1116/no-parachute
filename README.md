# NO PARACHUTE!

A single-file HTML5 Canvas skydiving survival game. You got sucked out of a torn airliner at 30,000 ft with no parachute. Steer, dodge the wreckage, read the ground, and land alive.

Play: https://no-parachute.netlify.app/

## The drop

- **30,000 ft** — the full fall: high-altitude blowout, mid-air debris field, then the ground rush.
- **15,000 ft** — skips the cloud deck and drops you straight into the main debris field.
- **7,500 ft** — a short, nasty ground-rush-only run.

Pick **Standard** or **Cadet** (Cadet softens crash damage to help new players learn the map).

## Controls

| Action | Desktop | Mobile |
| --- | --- | --- |
| Steer | WASD / Arrow keys | Tilt or drag anywhere on the game |
| SPREAD (brake, wider hitbox) | Space / Shift / Q | Hold SPREAD |
| TUCK (dive, smaller hitbox) | Z / Ctrl / E | Hold TUCK |
| Re-center tilt | — | RE-CENTER |
| Pause / resume | P or Esc | Pause button (auto-pauses when the tab is hidden) |
| Graphics quality | G or the GFX pill | GFX pill (Auto → Smooth → Crisp) |
| Restart | Space / Enter on end screen | JUMP AGAIN |

**SPREAD** slows your fall and gives the sharpest steering, but it widens your hitbox and holding it too long builds up buffeting. **TUCK** dives fast and shrinks your hitbox, but steering gets heavy and the camera zooms in. Neutral is the baseline.

## Reading the ground

Below 10,000 ft the reticle names the surface under you and tells you whether your current speed is safe.

| Surface | Max survivable impact | Notes |
| --- | --- | --- |
| Pine Canopy | 105 mph | Forgiving landing |
| Plowed Field | 100 mph | Forgiving landing |
| Lake | 105 mph with a fresh Tuck → Spread flare | 88 mph normally |
| Open Scrub | 90 mph | Tight margin |
| Highway | 88 mph | Fatal at cruise speed |
| Rock Ridge | 86 mph | Fatal at cruise speed |

Falling forever in SPREAD overshoots even the pine canopy limit. Tuck early to cross the map, then open into SPREAD to brake — and to set the flare over the lake.

## Scoring

`near misses × 100 + integrity × 10 + landing bonus + survival bonus`

- A **near miss** only counts when a chunky debris item passes close at collision depth and then leaves it — it is not a participation trophy for everything that falls by.
- Surviving adds 2,000 plus up to 2,000 for a soft landing, plus a surface bonus (lake 800, pine 500, field 300, others 250).
- Hitting debris costs integrity; lose it all and the run ends.
- The top scores are saved locally in your browser as a 3-letter leaderboard. No accounts, no server, no tracking.

## Share

The end screen has **COPY SCORE** with a ready-to-paste result line including your surface, speed, near misses, score and the game link. The Open Graph and X preview cards point at `og.png`.

## Tech

- One self-contained `index.html` with inline CSS and JS, zero runtime dependencies.
- Canvas 2D rendering, procedural terrain, procedural Web Audio wind and impact effects with an SFX toggle in the top bar.
- **GFX Auto** caps internal canvas resolution on large or high-DPI screens and lowers resolution plus cosmetic effects automatically when frames run long. Pick **Smooth** to lock the lighter settings or **Crisp** for maximum detail; the choice is saved on the device.
- Google Fonts (Barlow Condensed + JetBrains Mono) load non-blocking with system fallbacks, so the game still looks and plays right offline.
- Works on modern desktop and mobile browsers in portrait or landscape. `localStorage` keys are namespaced under `noParachute.*.v2`.

## Run locally

Open `index.html` in a browser. That's it.

## Deploy

This folder is a ready-made static site for GitHub + Netlify:

1. Push this folder to a GitHub repository.
2. In Netlify: **Add new site → Import an existing project**, pick the repo, leave build command empty and publish directory as `.`.
3. Netlify reads `netlify.toml` for cache and security headers.

Or drag this folder onto Netlify Drop for a quick deploy.

## Files

- `index.html` — the whole game
- `favicon.svg` — beacon icon
- `og.png` — 1200×630 social preview card
- `netlify.toml` — Netlify config and headers
- `README.md` — this file

Family-friendly, mildly perilous, no parachute.
