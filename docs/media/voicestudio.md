# VoiceStudio (`debpalash/voicestudio`)

[VoiceStudio](https://github.com/debpalash/VoiceStudio) is an open-source, local-first AI voice studio ("ElevenLabs alternative") supporting voice cloning, voice design, multi-speaker video dubbing, live dictation, transcription, and audiobook narration across **646 languages**. It ships an Electron desktop app, a FastAPI local backend (`localhost:3900`), OpenAI-compatible speech/transcription REST endpoints, a Streamable HTTP MCP server (`/mcp/`), CLI, mobile companion apps, and agent skills.

AGPL-3.0 licensed for the app (bundled `omnivoice` package is Apache-2.0; check individual model weights in the Model Manager — default `k2-fsa/OmniVoice` weights are CC-BY-NC).

---

## Summary

- **Voice Cloning & Voice Design:** Clone voices from clean reference audio or synthesize a new voice profile from text attributes (`describe_voice` / `design_voice`).
- **Multi-Speaker Dubbing & Narration:** Translate and dub videos with timed speech, queue long-form stories/audiobooks, and preserve background/non-speech audio.
- **Dictation & Local Transcription:** Floating dictation widget and local transcription (including `whisper.cpp`, `faster-whisper`) outputting plain text, timestamps, or `.srt`/`.vtt`.
- **Hardware & Engine Support:** Runs on Apple Silicon (Metal/MPS), NVIDIA CUDA, Vulkan (for supported GGUF engines like OmniVoice/CosyVoice on Windows & Linux), experimental Windows AMD ROCm (`gfx1030`/`gfx1031`/`gfx1032`), or CPU.
- **Automation Surface:** Local REST API (`http://localhost:3900`), OpenAPI discovery (`/openapi.json`), Streamable HTTP MCP endpoint (`http://localhost:3900/mcp/`), watch folders, and `skills/voicestudio/SKILL.md`.

---

## Best For

- Offline, local-first voice cloning, voice design, audiobook narration, and video dubbing without per-character cloud API bills.
- Giving AI agents local speech synthesis, voice cloning, transcription, and dubbing preparation via the built-in `/mcp/` server and `voicestudio` skill.
- Running multi-engine local TTS/ASR across desktop, Docker (CPU/CUDA/ROCm), or mobile devices.

## Avoid When

- You need commercial closed-source embedding or client work with non-commercial model weights without verifying Model Manager licenses (default OmniVoice weights are CC-BY-NC; app itself is AGPL-3.0 unless using Pro).
- You want a minimal, Python-only model inference script without a desktop app or FastAPI server (consider `Edge0-AI/Audio8_TTS` directly).

---

## Setup

### Desktop / One-Command Install

```bash
# macOS / Linux
curl -fsSL https://voicestudio.sh/install | sh

# macOS Homebrew cask
brew tap debpalash/tap
brew trust --cask debpalash/tap/voicestudio
brew install --cask debpalash/tap/voicestudio
```

```powershell
# Windows (PowerShell)
irm https://voicestudio.sh/install.ps1 | iex
```

Also available via Microsoft Store, Snap (`sudo snap install voicestudio`), AUR (`yay -S voicestudio-bin`), `.deb`, AppImage, and GitHub Releases (`debpalash/VoiceStudio/releases/latest`).

### Docker (CPU)

```bash
export OMNIVOICE_API_KEY="$(openssl rand -hex 32)"
docker run -d --name omnivoice \
  -p 127.0.0.1:3900:3900 \
  -e OMNIVOICE_API_KEY \
  -e OMNIVOICE_DATA_DIR=/app/omnivoice_data \
  -v omnivoice-data:/app/omnivoice_data \
  ghcr.io/debpalash/voicestudio:stable
```

### From Source

```bash
git clone https://github.com/debpalash/VoiceStudio.git
cd VoiceStudio
bun run dev          # installs JS + Python deps and launches Electron
```

### Agent Skill & MCP Setup

- In `project-utils`, the `voicestudio` skill is installed locally at `.agents/skills/voicestudio/SKILL.md` (with `LICENSE` and `LICENSE-NOTICE.md` in `.agents/voicestudio/`).
- Upstream install for all agents: `npx skills add debpalash/VoiceStudio`.
- **MCP Endpoint (Streamable HTTP):** `http://localhost:3900/mcp/` (keep trailing slash for compatibility with all versions).
- **Recommended MCP env vars** (set on the backend to avoid bloating LLM context with base64 WAVs):
  - `OMNIVOICE_MCP_OUTPUT_MODE=files` (returns `audio_url` / `output_path` instead of inline `wav_base64`)
  - `OMNIVOICE_MCP_BASE_PATH=/path/to/allowed/media` (required security boundary for file-path inputs/outputs)

---

## Common Commands & API Calls

```bash
# Check backend health, schema & voices
curl http://localhost:3900/health
curl http://localhost:3900/openapi.json
curl http://localhost:3900/v1/audio/voices

# OpenAI-compatible local TTS (save request JSON first)
curl --fail-with-body --show-error http://localhost:3900/v1/audio/speech \
  -H "Content-Type: application/json" \
  --data-binary @speech-request.json \
  --output speech.wav

# OpenAI-compatible local transcription
curl --fail-with-body --show-error http://localhost:3900/v1/audio/transcriptions \
  -F file=@clip.wav -F model=whisper-1 -F response_format=verbose_json
```

---

## Project Integration

- **Files generated:** Local VoiceStudio profile/project/model caches (`omnivoice_data`), generated WAV/Opus audio renders.
- **Files committed (in `project-utils`):** `.agents/skills/voicestudio/SKILL.md`, `.agents/voicestudio/LICENSE`, `.agents/voicestudio/LICENSE-NOTICE.md`, this tool note, and index updates in `README.md` and `MANIFEST.json`.
- **Files ignored:** Model weights (~2.3 GB for OmniVoice on first run), generated audio files, and `OMNIVOICE_API_KEY` credentials.
- **Required docs updates:** `README.md` and `MANIFEST.json`.

---

## Lessons Learned

- Set `OMNIVOICE_MCP_OUTPUT_MODE=files` and `OMNIVOICE_MCP_BASE_PATH` on the backend before heavy agent usage; default `resources` mode returns base64 WAV audio inline and quickly fills LLM context.
- On first `generate_speech`, OmniVoice downloads ~2.3 GB of weights inside the backend's timeout budget — download models ahead of time in the Model Manager or raise `OMNIVOICE_GENERATE_TIMEOUT_S`.
- `tts-1`, `tts-1-hd`, and `alloy` are OpenAI compatibility aliases; query `GET /v1/audio/voices` and use real `profile_id` values for repeatable voices.
- Always check per-model license flags in the Model Manager before commercial client work.

---

## Resources

- **GitHub Repository:** [debpalash/voicestudio](https://github.com/debpalash/voicestudio)
- **Website:** [voicestudio.sh](https://voicestudio.sh)
- **MCP & Docs:** [`docs/mcp.md`](https://github.com/debpalash/VoiceStudio/blob/main/docs/mcp.md) · [`docs/README.md`](https://github.com/debpalash/VoiceStudio/blob/main/docs/README.md)
- **License:** AGPL-3.0 (`LICENSE`, `LICENSE-NOTICE.md`)

---

## Status

Status: installed skill in this repository at `.agents/skills/voicestudio/SKILL.md` (requires running the VoiceStudio app/backend separately; upstream: `debpalash/voicestudio`)
Stars: 126.7k on GitHub
License: AGPL-3.0
