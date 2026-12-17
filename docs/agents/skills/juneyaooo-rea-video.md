# rea-video (`JuneYaooo/rea-video`)

[rea-video](https://github.com/JuneYaooo/rea-video) is an open-source video reverse-engineering CLI and AI agent skill that breaks down any video shot by shot — determining whether each shot was filmed live, AI-generated, 3D-rendered, code-animated, or screen-recorded — and builds an actionable remake plan in the layered [`VIDEO.md`](https://videomd.github.io/videomd/) format alongside an interactive HTML/PDF report.

Free, Apache-2.0, works offline with deterministic forensics, and optionally integrates with multimodal VLMs (Gemini, Doubao, or OpenAI-compatible endpoints) or multimodal coding agents.

---

## Summary

Instead of generating video directly or treating a clip as a single file, `rea-video` separates deterministic computer-vision/audio measurement from semantic visual review:

- **Shot-by-shot production classification:** Assigns each shot one of 11 base labels (`live_action`, `ai_video`, `avatar`, `cg_3d`, `anim_2d`, `stop_motion`, `film_footage`, `code_render`, `screen_capture`, `still_motion`, `static_hold`) plus AI edits applied over live footage (`ai_edits` such as face swap, lip sync, restyling, outfit/background replacement).
- **Deterministic forensics (offline, free):** Measures frame cadence and repeated-frame fingerprints, sensor/Immerkær noise, RANSAC optical flow (pan-and-zoom stills), flat-color/edge textures, GB 45438 / C2PA / editor metadata, OCR subtitle timelines (`.srt` / `.ass`), graphic stickers/PiP, and audio stems (`vocals.wav`, `music.wav`, `effects.wav`).
- **Dual outputs:**
  - **Human report (`report.html` / `report.pdf`):** Verdict, narrative/hook structure, cast/props, sound breakdown, camera/lighting/grade notes (12 live-action lighting setups with gear lists), packaging/overlays, remake plan, shot list, and uncertain points.
  - **Agent package (`VIDEO.md` + `video/`):** Progressive-disclosure Markdown package so AI agents read only the layer needed (card → overview/map → `video/timeline.md` → `video/shots/<id>.md`) instead of loading a massive `breakdown.json`.
- **Remake planning & execution handoff:** Batches AI shots into generation units matched to a target model's capability map (`minimax-h3` by default, or `seedance-2.5`, etc.), exports shooting schedules for live action, driving segments for dance/action (`drive`), Remotion/HTML specifications for code motion, and hands off AI generation/assembly to [`capsule-cinema`](https://github.com/JuneYaooo/capsule-cinema) or ChatCut.

---

## Best For

- Reverse-engineering reference videos to learn pacing, hooks, camera/lighting setups, and editing structure before making your own version.
- Checking whether shots in a video are live-action, AI-generated, 3D-rendered, code-animated, or screen recordings — and identifying which real user assets (photos, recordings, product references) must be supplied.
- Extracting timed subtitle files (`.srt` / `.ass`), separated audio stems (vocals, music, sound effects), and beat-aligned cut/rhythm breakdowns.
- Feeding structured, token-efficient video context (`VIDEO.md`) to Claude Code, Codex, or Antigravity to plan remakes with `capsule-cinema`, Remotion/HyperFrames, or manual filming.
- Frame-by-frame analysis of special moments (magic trick reveals, twists, climaxes, continuity errors) via `rea-video moments`.

## Avoid When

- You want a one-click lookalike video generator without analyzing production layers (upstream recommends tools like Hypit for quick lookalikes).
- You need to break down multi-episode short dramas with a continuous narrative (upstream points to `JuneYaooo/rea-toon` instead).
- You only need a quick metadata check (`rea-video probe` works without running a full `decompose`, or `ffprobe` directly).
- You intend to re-upload or reuse someone else's footage, likeness, or audio without rights.

---

## What It Detects

| Category | Extracted Signals & Outputs |
| --- | --- |
| **Base visual method (11 labels)** | `live_action`, `ai_video`, `avatar`, `cg_3d`, `anim_2d`, `stop_motion`, `film_footage`, `code_render`, `screen_capture`, `still_motion`, `static_hold` (plus `ai_edits` on live footage) |
| **Live-action shooting** | Shot size, camera height/movement (handheld/gimbal/tripod), 12 lighting setups with gear hints, lighting ratio/softness/color temperature, color grade, jump cuts & punch-ins |
| **Packaging & overlays** | Whole-timeline OCR subtitles (`packaging/subtitles.srt`), styled text & ASS animations (`packaging/overlays.ass`), stickers / PiP crops (`packaging/sticker_XX.jpg`), and sound-effect sync |
| **Real assets** | Embedded real pixels (screen recordings, photos, video inserts) vs. reference assets (products, characters, logos needed to regenerate AI shots) |
| **Sound** | Dry vocals (with optional local ASR & speaker separation), music BPM/key/sections, separated SFX clips (`sfx/`), beat-sync cut ratio |
| **Special moments** | Frame-by-frame numbered diagrams (`M1.jpg`), slow-motion change clips, and reveal shorts (`moments/`) |

### Reported Benchmark Accuracy (Upstream `README.md`)

| Mode | Tuning Set (15) | Holdout (9 / 7) | Re-encoded WeChat Videos (10) |
| --- | --- | --- | --- |
| Tools only (offline, free) | 98.3% | 99.6% / 98.9% | 88.6% |
| + vision model (Gemini) | — | 99.6% / 99.8% | 99.6% |
| + agent visual review | — | 99.6% / 99.8% | 100% |

Platform downloads strip metadata and sensor noise via recompression, so visual review (via `--vlm` or multimodal agent `review` + `apply-review`) is important for re-encoded clips.

---

## Setup

### Prerequisites

- **Python ≥ 3.10** (Python **3.10–3.14** recommended because `onnxruntime` prebuilt wheels may lag brand-new Python releases).
- **FFmpeg (`ffmpeg` + `ffprobe`)**:
  - Windows: `winget install Gyan.FFmpeg` (or `choco install ffmpeg`)
  - macOS: `brew install ffmpeg`
  - Ubuntu/Debian: `sudo apt install ffmpeg`
- Optional: Chrome, Chromium, or Edge for `rea-video pdf` (override path with `REA_CHROME`).

### Install CLI & Extras

```bash
# Install CLI + OCR directly from GitHub
pip install "rea-video[ocr] @ git+https://github.com/JuneYaooo/rea-video"

# Add local speech recognition & speaker diarization (sherpa-onnx)
pip install "rea-video[ocr,asr] @ git+https://github.com/JuneYaooo/rea-video"

# Verify
rea-video --help
```

Or install from a clone with the helper script (handles `pip` / `pipx` / `.venv`, deduplicates `opencv-python` vs `opencv-python-headless`, and links the skill to `~/.claude`, `~/.codex`, `~/.agents`, `~/.gemini`):

```bash
git clone https://github.com/JuneYaooo/rea-video && cd rea-video
bash scripts/install_skill.sh
```

**Windows (PowerShell without Git Bash):**

```powershell
git clone https://github.com/JuneYaooo/rea-video; cd rea-video
pip install ".[ocr]"
# Link skill via Junction (no admin required)
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
New-Item -ItemType Junction -Path "$HOME\.claude\skills\rea-video" -Target "$PWD\skills\rea-video"
```

> **Note (`opencv-python` conflict on Python ≤ 3.12):** Manual `pip install ".[ocr]"` pulls `rapidocr-onnxruntime`, which installs `opencv-python` over `opencv-python-headless` in the same `cv2` directory. If you install manually on Python ≤ 3.12, run once afterward (`install_skill.sh` automates this):
> ```bash
> pip uninstall -y opencv-python && pip install --force-reinstall --no-deps "opencv-python-headless>=4.8,<5"
> ```

### Install Agent Plugin / Skill

```bash
# Codex
codex plugin marketplace add JuneYaooo/rea-video
codex plugin add rea-video@rea-video

# Claude Code
claude plugin marketplace add JuneYaooo/rea-video
claude plugin install rea-video@rea-video

# Antigravity (Skills CLI)
npx skills add JuneYaooo/rea-video -g -a antigravity -y
```

In this repository (`project-utils`), the upstream `SKILL.md` and its 14 reference guides are already checked in under `.agents/skills/rea-video/` for project-local discovery. You still need the `rea-video` Python CLI and `ffmpeg` installed on your machine before an agent can run it.

### Language & Optional VLM Configuration

Reports and CLI messages default to Chinese (`zh`). Switch to English permanently or per run:

```bash
rea-video prefs lang en
# or pass --lang en per decompose / apply-review call
```

To enable an external VLM (recommended for recompressed videos, not required):

```bash
# Option A: Gemini (evaluates clips with audio)
export GEMINI_API_KEY=...
# Optional model override: export REA_GEMINI_MODEL=...

# Option B: OpenAI-compatible multimodal endpoint (takes precedence if set)
export REA_VLM_BASE_URL=https://.../v1
export REA_VLM_API_KEY=...
export REA_VLM_MODEL=gpt-4o

# Recommended: store secrets in an untracked .env file and pass --env-file
rea-video --env-file /path/to/.env decompose ref.mp4 -o out/ref --vlm --lang en
```

First-run local model downloads go to `$REA_VIDEO_MODELS` (default `~/.cache/rea-video/models`): UVR MDX-Net (~67 MB for vocals/music) and BandIt v2 (~149 MB for SFX), plus optional OCR (~8–14 MB) and ASR/speaker models (~160 MB + ~35 MB, or ~90 MB for `--asr-lang bn`).

---

## Common Commands

```bash
# 1. Offline deterministic breakdown (free, English output)
rea-video decompose ref.mp4 -o out/ref --lang en
rea-video summary out/ref/breakdown.json

# 2. VLM-assisted breakdown
rea-video --env-file .env decompose ref.mp4 -o out/ref --vlm --lang en

# 3. Multimodal-agent review without an external VLM
rea-video survey ref.mp4 -o out/ref            # overview + detail contact sheets for cuts & keyframes
rea-video decompose ref.mp4 -o out/ref --lang en
rea-video review out/ref                        # writes review_tasks.json & review_answers.json
# (Agent inspects shots/shot_XXX.jpg and fills review_answers.json)
rea-video apply-review out/ref --by antigravity --lang en
rea-video summary out/ref/breakdown.json

# 4. Utilities: stems, metadata probe, frame grid, special moments, PDF, validation
rea-video stems ref.mp4 -o out/ref
rea-video probe ref.mp4
rea-video tiles ref.mp4 --start 12.3 --end 13.1 --every 0.1 -o out/ref/check.jpg
rea-video moments out/ref
rea-video videomd out/ref --check
rea-video pdf out/ref
rea-video clean-paths out/ref --apply           # strip local machine paths before sharing

# 5. Persistent corrections & preferences (stored in ~/.rea-video or $REA_VIDEO_HOME)
rea-video correct out/ref --shots 3 --label still_motion --note "Slow zoom on photo"
rea-video prefs engine seedance-2.5
rea-video memory

# 6. Remake planning & assembly (with capsule-cinema)
rea-video models                                # list supported video models in capability map
rea-video models seedance-2.5                   # inspect prompt & keyframe requirements
rea-video plan out/ref --model seedance-2.5     # builds part 2 of report from remake/intent.yaml
rea-video remake-plan out/ref/breakdown.json --capsule-root ~/code/github/capsule-cinema
rea-video remake-run out/ref/remake/jobs.json --dry-run
rea-video remake-run out/ref/remake/jobs.json   # billed calls
rea-video assemble out/ref/breakdown.json out/ref/remake/results.json --overlays
rea-video drive out/ref                         # driving clips for dance/action shots
rea-video drive out/ref --join                  # reassemble generated motion segments
```

---

## Output Structure (`VIDEO.md` & Report)

Agents should read `VIDEO.md` layer by layer instead of reading `breakdown.json` or `report.md` directly:

1. `out/<name>/VIDEO.md` — Frontmatter card (`made_mix`, `confidence`, `readers`, `source.sha256`) + overview, verdict, remake summary, real assets, and token-sized file map.
2. `out/<name>/video/timeline.md` — One line per shot (`~` keys are inferred; non-`~` keys are visible/measured).
3. `out/<name>/video/*.md` — Topic slices (`content.md`, `cast.md`, `sound.md`, `rhythm.md`, `moments.md`, `look.md`, `packaging.md`, `remake.md`).
4. `out/<name>/video/shots/<id>.md` & `shots/shot_XXX.jpg` — Per-shot deep inspection and contact sheets.
5. `out/<name>/report.html` (or `report.pdf`) — Human-readable report.

---

## Project Integration

- **Files generated (when analyzing videos):** `out/<name>/` (`VIDEO.md`, `video/`, `report.html`, `breakdown.json`, `storyboard.jpg`, `shots/`, `stems/`, `packaging/`, `sfx/`), cached models in `~/.cache/rea-video/models`, and user memory/prefs in `~/.rea-video`.
- **Files committed (in `project-utils`):** `.agents/skills/rea-video/SKILL.md`, `.agents/skills/rea-video/references/*.md` (14 files), `.agents/rea-video/LICENSE`, `.agents/rea-video/NOTICE`, this tool note, and index updates in `README.md`, `MANIFEST.json`, and `QUICK_START.md`.
- **Files ignored:** Any local breakdown output directories (`out/`), `.env` files containing `GEMINI_API_KEY` or `REA_VLM_API_KEY`.
- **Required docs updates:** `README.md`, `MANIFEST.json`, and `QUICK_START.md`.

---

## Lessons Learned

- Always check the `VLM:` line in `rea-video summary out/ref/breakdown.json`: `failed` or `not_configured` means the run fell back to deterministic forensics only.
- On recompressed social/platform downloads, deterministic noise and metadata are stripped; run `rea-video review` + `apply-review` (with a multimodal agent) or `--vlm` to avoid false AI/live-action splits.
- Even when `--vlm` is enabled, have the agent visually check disputed shots (`review_tasks.json`) — VLMs can hallucinate artifacts (e.g., mistaking stylized 3D for real/AI or misreading UI screens) and deterministic rules require verifying cited evidence.
- Never commit API keys or open `.env` files in prompts; pass VLM credentials through `--env-file <path>`.
- Do not call `rea-video remake-run` without `--dry-run` and explicit user confirmation first (it triggers billed model calls).

---

## Resources

- **GitHub Repository:** [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video)
- **Website:** [reavideo.ai](https://www.reavideo.ai)
- **VIDEO.md Spec:** [videomd.github.io/videomd](https://videomd.github.io/videomd/) ([videomd/videomd](https://github.com/videomd/videomd))
- **English Docs:** [workflow.md](https://github.com/JuneYaooo/rea-video/blob/main/docs/en/workflow.md) · [cli.md](https://github.com/JuneYaooo/rea-video/blob/main/docs/en/cli.md) · [what-it-detects.md](https://github.com/JuneYaooo/rea-video/blob/main/docs/en/what-it-detects.md) · [videomd.md](https://github.com/JuneYaooo/rea-video/blob/main/docs/en/videomd.md) · [replicate.md](https://github.com/JuneYaooo/rea-video/blob/main/docs/en/replicate.md)
- **Companion Remake Pipeline:** [JuneYaooo/capsule-cinema](https://github.com/JuneYaooo/capsule-cinema)
- **License:** Apache-2.0

---

## Status

Status: installed in this repository under `.agents/skills/rea-video/` (`SKILL.md` + 14 reference files; Apache-2.0 `LICENSE` and `NOTICE` in `.agents/rea-video/`). The `rea-video` Python CLI (`>=3.10`) and `ffmpeg` must be installed locally before executing breakdown commands (upstream: `JuneYaooo/rea-video`).
