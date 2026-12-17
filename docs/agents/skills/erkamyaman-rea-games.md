# rea-games (`erkamyaman/rea-games`)

[rea-games](https://github.com/erkamyaman/rea-games) is an open-source game reverse-engineering toolkit and AI agent skill (part of the `rea` family alongside `JuneYaooo/rea-video` and `erkamyaman/rust-anything`). It records unmodified original games under deterministic clock and seeded RNG control, specifies behavior in the open `GAME.md` format, rebuilds clean-room ports across engines (Web, Godot 4.4, Rust/Bevy, Unity), and proves exact frame-by-frame equivalence.

MIT licensed (unmodified third-party originals in `originals/` keep their respective licenses in `NOTICE`).

---

## Summary

Rather than translating source code line by line or judging visuals by eye, `rea-games` enforces clean-room behavioral verification:

- **Deterministic Recording (`record`):** Wraps the unmodified original game in a controlled clock (`requestAnimationFrame` + explicit `dt` steps) and seeded `Math.random` RNG, saving every random draw into a `tape` alongside `inputs` and per-frame `trace` states (`cases/*.json`).
- **Behavior Spec (`GAME.md`):** Captures game constants, intra-step order of operations, formulas, original quirks/bugs (must be preserved to match), and what visual/audio aspects are not modeled.
- **Clean-Room Multi-Engine Ports:** Rebuilds pure game logic (no DOM, no wall clock, injected RNG) from `GAME.md` into Web Canvas, Godot 4.4 (GDScript), Rust (Bevy), Unity (C#), and Capacitor Android wrappers; each port reads cases without `trace` on stdin and outputs `{trace, tapeUsed}`.
- **Exact Verification & Mutation Testing (`verify`):** Compares every recorded state and RNG draw, printing the exact first mismatch path (e.g., `trace[412].tRex.yPos: 46 != 45.5`). Ports must also be broken intentionally in 3+ ways (constants, collision offsets, spawn odds) to prove `verify` catches regressions.
- **Shipped Reference Portfolio:** 10 games verified across 850,252 recorded inputs (2048, Dino, Canvas Bird, Blocks, Bricks, Paddles, Mines, Cruel Mines, Snake, Rocks).

---

## Best For

- Reverse-engineering deterministic 2D/arcade or browser games and porting them cleanly to Web, Godot, Rust/Bevy, or Unity with mathematical proof of identical gameplay.
- Giving Claude Code or Codex a disciplined clean-room specification (`GAME.md`) and verification loop so AI-written ports don't drift subtly on physics, collision, or RNG order.
- Studying how classic game mechanics, quirks, and edge states behave under exhaustive input/state traces.

## Avoid When

- You need to replicate exact copyrighted art, audio, or trademarked names rather than clean-room behavior.
- The target game is non-deterministic, relies on multiplayer networking, or has internal state that cannot be observed via DOM/canvas draw-call instrumentation without modifying the original.
- You are reverse-engineering video rather than interactive games (use `JuneYaooo/rea-video`).

---

## Setup

### Prerequisites

- **Node.js 22+**
- **Playwright + Chromium** (for recording browser games): `npm install --no-save playwright && npx playwright install chromium` (or set `PLAYWRIGHT_PATH` to an external install)
- Optional engine toolchains for non-web ports: `cargo` (Rust/Bevy), Godot 4.4 (`REA_GODOT=/path/to/godot`), or `.NET 10 SDK` (`dotnet` for Unity headless runner).

### Install as Agent Plugin / Skill

```bash
# Claude Code
claude plugin marketplace add erkamyaman/rea-games
claude plugin install rea-games@rea-games

# Codex
codex plugin marketplace add erkamyaman/rea-games
codex plugin add rea-games@rea-games
```

In this repository (`project-utils`), the upstream `SKILL.md` is installed locally at `.agents/skills/rea-games/SKILL.md` (with `LICENSE` and `NOTICE` in `.agents/rea-games/`). Clone `erkamyaman/rea-games` and install Node 22+ / Playwright when running the CLI commands.

---

## Common Commands

```bash
# Clone & inspect available games
git clone https://github.com/erkamyaman/rea-games.git
cd rea-games
node bin/rea-games.mjs list

# Verify all shipped ports across Web / Godot / Bevy / Unity
node bin/rea-games.mjs verify all

# Reverse-engineer & port a new game
node bin/rea-games.mjs new my-game              # scaffold games/my-game/
node bin/rea-games.mjs record my-game           # record original cases (*.json)
node bin/rea-games.mjs verify my-game --port web
node bin/rea-games.mjs pack my-game             # gzip cases for git (or `pack all`)
node scripts/bundle.mjs                         # bundle web play page into docs/play/
```

---

## Project Integration

- **Files generated (in `rea-games` workspace):** `games/<game>/game.json`, `record.mjs`, `GAME.md`, `cases/*.json` (gzipped via `pack`), `ports/*`, and bundled playable HTML in `docs/play/`.
- **Files committed (in `project-utils`):** `.agents/skills/rea-games/SKILL.md`, `.agents/rea-games/LICENSE`, `.agents/rea-games/NOTICE`, this tool note, and index updates in `README.md` and `MANIFEST.json`.
- **Files ignored:** Unpacked raw traces/artifacts when compressed via `pack`, local Playwright cache.
- **Required docs updates:** `README.md` and `MANIFEST.json`.

---

## Lessons Learned

- Never modify the original game or hand-edit a trace — wrap the browser clock and RNG externally, and always fix the port when `verify` reports a mismatch.
- Keep separate RNG streams for purely cosmetic effects (clouds, background particles) and document them in `GAME.md` so visual polish doesn't desynchronize gameplay `tape` verification.
- Never loosen comparisons with rounding/tolerances unless `GAME.md` explicitly justifies why and by how much; always run 3+ intentional break checks to confirm your verification harness isn't a no-op.
- Respect trademarks and licenses: store unmodified originals under `originals/<game>` with their license file and update `NOTICE`, and rename trademarked genres (e.g., `blocks`, `bricks`, `paddles`, `mines`, `rocks`).

---

## Resources

- **GitHub Repository:** [erkamyaman/rea-games](https://github.com/erkamyaman/rea-games)
- **Live Playable Rebuilds:** [erkamyaman.github.io/rea-games](https://erkamyaman.github.io/rea-games/)
- **Skill Definition:** [`skills/rea-games/SKILL.md`](https://github.com/erkamyaman/rea-games/blob/main/skills/rea-games/SKILL.md)
- **Related `rea` Tools:** [`JuneYaooo/rea-video`](https://github.com/JuneYaooo/rea-video) · [`erkamyaman/rust-anything`](https://github.com/erkamyaman/rust-anything) · [`morluto/rea`](https://github.com/morluto/rea)
- **License:** MIT

---

## Status

Status: installed in this repository under `.agents/skills/rea-games/SKILL.md` (with `LICENSE` and `NOTICE` in `.agents/rea-games/`). Clone `erkamyaman/rea-games` with Node 22+ to run `bin/rea-games.mjs` locally.
Stars: 821 on GitHub
License: MIT
