# editonny (`soumatheusgomes/editonny`)

[editonny](https://github.com/soumatheusgomes/editonny) is a free, open-source conversational local video editing skill for **Claude Code** (`/editonny`) and **Codex** (`$editonny`). It removes pauses, audible breaths, mistakes, and repeated takes, adds styled word-by-word captions, reframes across aspect ratios, and turns speech segments into motion scenes using a bundled catalog of 145 motion scenes and 79 videos.

MIT licensed for first-party code and documentation (bundled assets and third-party engines retain their own licenses).

---

## Summary

`editonny` wraps local transcription, waveform cutting, caption rendering, and motion-scene generation behind a strict confirmation-first agent workflow:

- **Approval-First Workflow:** Every editing task follows **inspect → 10-area settings card → wait for explicit user approval → edit & preview an 8–15s sample → export & verify**. Even detailed prompts require showing the settings card before writing permanent workspaces or full renders.
- **Editorial Speech Cleanup:** Cuts pauses, breaths, false starts, and redundant repetitions while keeping complete words, intentional pauses, and original speech language.
- **Captions & Reframing:** Generates word-by-word highlighted captions (Impact, Clean, Handwritten, Marker styles) verified with local OCR, and reframes footage across `9:16`, `16:9`, `1:1`, and `4:5` keeping subjects centered.
- **Visual Motion Scenes:** Bundles 145 catalog motion scenes and 79 sample clips (`skills/editonny/visuals/`) to illustrate lists, comparisons, numbers, and questions/answers, alongside a Next.js web guide (`web/`) for browsing scenes and building requests.
- **Conservative Defaults:** Preserves source color, brightness, FPS, and geometry (never applies automatic color grades or unrequested background music/SFX).

---

## Best For

- Talking-head, lesson, sales, or vertical Reel/short edits where you want an agent to trim dead air/retakes, burn captions, and optionally insert motion-graphic callouts locally.
- Creators using Claude Code or Codex who want an explicit pre-edit settings approval card and sample preview before committing to a full export.
- Teams wanting to browse a ready-made request builder and 145-scene catalog via the local web guide (`editonny.py guide`).

## Avoid When

- You need fine-grained manual timeline scrubbing or NLE track editing (use LosslessCut, OpenCut, or BananaV).
- You want a lightweight pure-FFmpeg CLI/MCP toolset without bundled catalog videos or browser/OCR rendering dependencies (use `kajisho5/ffmpeg-skill`).
- You want shot-level reverse engineering and forensic AI/live-action classification (use `JuneYaooo/rea-video`).

---

## Setup

### Prerequisites

- **Claude Code** or **Codex**
- **Python 3.9+** for the launcher (engine uses `>=3.10,<3.14` managed through `uv`)
- **uv** Python manager
- **FFmpeg** and **ffprobe** on `PATH`
- **Node.js and npx** (`22.13+` or `24+`)
- **Local OCR** for caption verification: Apple Vision (macOS) or Tesseract

### Option A: Agent-Guided Install

Ask Claude Code or Codex to clone `https://github.com/soumatheusgomes/editonny`, read `skills/editonny/SKILL.md`, and run its full setup procedure (`skills/editonny/references/setup.md`), verifying with diagnostics and a synthetic sample before removing the temporary clone.

### Option B: Terminal Install

```bash
git clone https://github.com/soumatheusgomes/editonny.git
cd editonny
python3 install.py --target both   # --target codex or --target claude for one agent
```

Shared installation lives at `~/.local/share/editonny`, symlinked into agent skill directories.

---

## Common Commands

```bash
# Health check & bundled media status
python3 ~/.local/share/editonny/scripts/editonny.py doctor
python3 ~/.local/share/editonny/scripts/editonny.py media status

# Search bundled motion scene catalog & inspect footage
python3 ~/.local/share/editonny/scripts/editonny.py catalog "three steps"
python3 ~/.local/share/editonny/scripts/editonny.py inspect /path/to/video.mp4 --json

# Launch local web guide & scene catalog browser (from repo checkout)
npm ci
python3 editonny.py guide          # http://localhost:4173 (or npm run dev on :3000)

# Package plugin archive with SHA-256 (into dist/)
python3 scripts/package.py
```

Example agent prompt after restarting Claude Code (`/editonny`) or Codex (`$editonny`):

```text
$editonny
Edit a 45-second vertical video from /path/to/footage.
Keep complete takes, clean pauses, breaths, and mistakes, and add clear captions.
Verify an 8-15 second sample before finishing the export.
```

---

## Project Integration

- **Files generated:** `~/.local/share/editonny` (shared installation), and per-job editing outputs under `~/Downloads/editonny/<date>-<title>/` (`exports/` for final MP4s, `project/` for working files).
- **Files committed (in `project-utils`):** This tool note and index entries in `README.md` and `MANIFEST.json` (kept doc-only because `skills/editonny/visuals/` bundles 79 videos).
- **Files ignored:** Rendered videos, transcription caches, and temporary `.work/` outputs.
- **Required docs updates:** `README.md` and `MANIFEST.json`.

---

## Lessons Learned

- The engine requires Python `>=3.10,<3.14` through `uv`; check `doctor --json` before editing if your default Python is 3.14+.
- Registration alone is not full readiness: `skills/editonny/references/setup.md` also prepares the renderer/browser, default transcription model, and local OCR for caption checks.
- Additional music or sound effects are strictly opt-in (`workflow.audio.music` / `workflow.audio.effects` stay off unless explicitly requested).
- Do not modify `DESIGN.md` / guide text without running `npm run readme:art`, or `npm test` will fail banner checks.

---

## Resources

- **GitHub Repository:** [soumatheusgomes/editonny](https://github.com/soumatheusgomes/editonny)
- **Skill Entrypoint & Setup:** [`skills/editonny/SKILL.md`](https://github.com/soumatheusgomes/editonny/blob/main/skills/editonny/SKILL.md) · [`docs/installation.md`](https://github.com/soumatheusgomes/editonny/blob/main/docs/installation.md)
- **License:** MIT (`LICENSE.md`; third-party engines/media under `THIRD_PARTY_NOTICES.md`)

---

## Status

Status: active pre-release (v1 `project.json` foundation)
Stars: 862 on GitHub
License: MIT
