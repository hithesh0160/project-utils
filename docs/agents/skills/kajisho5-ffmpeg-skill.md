# ffmpeg-skill (`kajisho5/ffmpeg-skill`)

[ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) is a local video and audio editing skill and MCP server for coding agents (Claude Code, Cursor, Codex, Gemini CLI). It ships **41 Python 3.10+ standard-library tools** around local FFmpeg 6.1+ with a parser-derived machine-readable execution contract (**SPEC**), lossless-first cutting, automatic output probing, contact-sheet visual verification, and an HTML review page.

MIT licensed, zero Python third-party dependencies, no cloud uploads, no API keys required.

---

## Summary

Instead of letting an agent guess raw `ffmpeg` filter strings and exit-0 mistakes, `ffmpeg-skill` enforces a typed **probe → plan → edit → check → verify → look** workflow:

- **Self-Producing Execution Contract (SPEC):** Every script's `input_schema` (for both `contract --json` and MCP `tools/list`) is derived directly at runtime from its Python `argparse` parser, preventing CLI/MCP schema drift.
- **41 Typed Tools (12 `stable` in 4.x, 29 `beta`):** Covers probing, scenes/beats/optical-flow shot analysis, lossless/smart GOP cuts, joining, silence/filler removal, reframing, cropping, stabilization, speed ramps, B-roll, waveform audiograms, multicam audio-sync switching, voice cleanup/EQ/dynamics/ducking, EBU R128 loudness normalization, multi-language SRT/ASS/karaoke captions, overlays, brand-kit motion graphics, HDR-to-SDR tone mapping, platform delivery presets/checks (`tiktok`, `reels`, `shorts`, `youtube`, `x`, `linkedin`, `facebook`, `podcast`), and declarative `project.json` orchestration (`render.py`, `batch.py`).
- **Safety & Verification Guarantees:** Refuses raw shell strings and raw filter graphs, refuses to overwrite sources (`output_exists` unless `--overwrite`), re-probes outputs after writing, and produces contact sheets (`look.py`) plus a local HTML review page (`_review.py`).
- **MCP Server (`mcp/server.py`):** Exposes the core 12 tools by default (or all 41 via `FFMPEG_SKILL_MCP_FULL=1`, or a custom list via `FFMPEG_SKILL_MCP_TOOLS`), supports `FFMPEG_SKILL_ROOTS` path sandboxing and MCP progress notifications, and exposes 5 workflow prompt recipes (`reel`, `podcast`, `multicam`, `delivery_check`, `hdr`).

---

## Best For

- Letting coding agents edit, cut, reframe, caption, normalize, and package local video/audio files offline without uploading footage.
- Generating platform-ready vertical/social deliverables (`reels`, `tiktok`, `shorts`, `youtube`, `podcast`) with automated safe-zone caption fitting, loudness verification, and compliance checks (`check.py`).
- Deterministic batch processing (`batch.py`) and timeline export to Final Cut Pro / DaVinci Resolve / Premiere (`.fcpxml`, `.xml`, `.edl`, `.otio` via `render.py --export-timeline`).
- Pairing with `remotion-ffmpeg-skill`, `rea-video`, or `editonny` for media inspection, cutting, and final verification.

## Avoid When

- You need an interactive GUI timeline editor (use LosslessCut, OpenCut, or BananaV).
- You want generative AI video/image synthesis or talking-head avatars (no generative models are included).
- You need automatic face/subject tracking for reframing without providing a `--crop-path` (the skill crops around a center or caller/vision-chosen `--crop-x`/`--crop-y` coordinate).
- You need inpainting for moving watermarks or dynamic burned-in subtitles (`redact.py --mode delogo` only blends a static known rectangle).

---

## Setup

### Prerequisites

- **FFmpeg 6.1+** (`ffmpeg` and `ffprobe` on `PATH`):
  - Windows: `winget install Gyan.FFmpeg`
  - macOS: `brew install ffmpeg-full` (plain `ffmpeg` lacks `subtitles`/`drawtext`/`zscale`; link or prepend `$(brew --prefix ffmpeg-full)/bin` to `PATH`)
  - Ubuntu/Debian: `sudo apt install ffmpeg`
- **Python 3.10+** (standard library only; 3.11+ planned for v5.0).
- **Node 16+** (only for the `npx` installer).
- **Optional local ASR** for `caption.py --transcribe` / `silence.py --transcribe`: `pip install faster-whisper` (or `whisper.cpp`, `openai-whisper`, `parakeet-mlx`).

### Install as Skill, Plugin, or MCP

```bash
# One-command setup (installs skill for detected agents + installs FFmpeg if missing + runs doctor)
npx ffmpeg-skill setup

# Targeted installs via npm
npx ffmpeg-skill              # Claude Code -> ~/.claude/skills/ffmpeg-skill
npx ffmpeg-skill --cursor     # Cursor      -> ~/.cursor/skills/ffmpeg-skill
npx ffmpeg-skill --codex      # Codex       -> ~/.agents/skills/ffmpeg-skill
npx ffmpeg-skill --all        # All three
npx ffmpeg-skill --project    # Project-local -> ./.claude/skills/ffmpeg-skill

# Claude Code plugin
/plugin install ffmpeg-skill --marketplace kajisho5/ffmpeg-skill

# Codex plugin
codex plugin marketplace add kajisho5/ffmpeg-skill
codex plugin add ffmpeg-skill@ffmpeg-skill

# Gemini CLI extension
gemini extensions install https://github.com/kajisho5/ffmpeg-skill
```

**MCP server config:**

```json
{
  "mcpServers": {
    "ffmpeg-skill": {
      "command": "npx",
      "args": ["-y", "ffmpeg-skill", "mcp"],
      "env": {
        "FFMPEG_SKILL_ROOTS": "/path/to/videos"
      }
    }
  }
}
```

> On Windows, `python` (or `py -3`) is typically on `PATH` rather than `python3`; if calling `mcp/server.py` directly, set `"command": "python"`.

---

## Common Commands

```bash
# Diagnostics & machine-readable contract
npx ffmpeg-skill doctor
npx ffmpeg-skill doctor --json
npx ffmpeg-skill contract --json --tool cut

# Probe & inspect
python3 scripts/probe.py input.mp4 --compact
python3 scripts/scenes.py input.mp4 --beats --shots --json
python3 scripts/look.py output.mp4 --tiles 3x2 --safe reels -o check.png

# Lossless / smart / silence cuts
python3 scripts/cut.py input.mp4 --segments 0:45-1:20,5:00-5:25 --accurate -o cut.mp4 --json-brief
python3 scripts/cut.py input.mp4 --start 10 --end 30 --smart -o smart.mp4
python3 scripts/silence.py talk.mp4 --threshold -35 --speech-aware -o tight.mp4

# Reframe, captions, audio & loudness
python3 scripts/fit.py clip.mp4 --aspect 9:16 --fit crop --crop-x 0.5 -o vert.mp4
python3 scripts/caption.py vert.mp4 --srt subs.srt --platform reels --animate pop --karaoke -o cap.mp4
python3 scripts/audio.py talk.mp4 --voice medium --music bed.wav --duck-amount 0.6 -o mix.mp4
python3 scripts/loudness.py mix.mp4 -I -14 --tp -1 -o norm.mp4

# One-shot platform delivery & verification
python3 scripts/render.py talk.mp4 --template reels --cues cues.txt
python3 scripts/check.py final.mp4 --platform reels --content
python3 scripts/export.py vert.mp4 --preset youtube --hw -o yt.mp4
```

Shared flags across tools: `--dry-run`, `--plan FILE`, `--json`, `--json-brief`, `--overwrite`, `--fast`, `--progress`, `--timeout SECONDS` (default `1800`, `0` disables).

---

## Project Integration

- **Files generated:** Edited media outputs (`<input>_<operation>.<ext>` by default), optional `--plan` JSON + `<plan>.audit.jsonl` logs, HTML review/delivery pages (`_review.py`, `report.py`), and opt-in usage log if `FFMPEG_SKILL_USAGE_LOG=1` is set.
- **Files committed (in `project-utils`):** This tool note and index entries in `README.md` and `MANIFEST.json` (the ~2.7 MB plugin skill bundle is kept out of `project-utils`; install via `npx ffmpeg-skill` or plugin marketplace when needed).
- **Files ignored:** Rendered video/audio outputs, temporary preview sheets, and local plan caches.
- **Required docs updates:** `README.md` and `MANIFEST.json`.

---

## Lessons Learned

- Check `doctor --json` per-tool `tools.<name>.usable` rather than just top-level `ok`: a build missing `libvidstab` or `libass` flips `ok` to `false` even when cutting, joining, audio, and export still work.
- Reframe before burning captions or graphics — text burned prior to a crop or aspect change can be clipped outside the frame.
- On long 1080p+ full re-encodes (e.g., 1-hour masters), raise `--timeout` (`--timeout 0`) or pass `--fast` to avoid hitting the 1800s default per-command limit.
- Set `FFMPEG_SKILL_ROOTS` when running over MCP so file access stays confined to approved media folders.
- GPU encoding (`--hw` or `FFMPEG_SKILL_HW=1`) uses Apple VideoToolbox or NVIDIA NVENC (SDR) and automatically falls back to CPU if refused by the driver; benchmarked faster but larger bitrate at matched SSIM.

---

## Resources

- **GitHub Repository:** [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)
- **Website & Demos:** [kajisho5.github.io/ffmpeg-skill](https://kajisho5.github.io/ffmpeg-skill/) · [Use cases](https://github.com/kajisho5/ffmpeg-skill/blob/main/docs/use-cases/README.md)
- **Contract & MCP Docs:** [docs/contract.md](https://github.com/kajisho5/ffmpeg-skill/blob/main/docs/contract.md) · [references/scripts.md](https://github.com/kajisho5/ffmpeg-skill/blob/main/references/scripts.md)
- **npm Package:** [ffmpeg-skill](https://www.npmjs.com/package/ffmpeg-skill)
- **Position Paper:** [What Is Verification-Driven Coding?](https://doi.org/10.5281/zenodo.23720216)
- **License:** MIT

---

## Status

Status: production-ready (v4.x, active development)
Stars: 16.3k on GitHub
License: MIT
