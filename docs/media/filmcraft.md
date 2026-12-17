# FilmCraft (`storytold/filmcraft`)

[FilmCraft](https://github.com/storytold/filmcraft) is an open-source non-linear video editor (NLE) written from scratch in pure Rust (`egui` + `wgpu`) for macOS, Windows, Linux, FreeBSD, and WebAssembly browsers. It implements its own codecs and containers without FFmpeg at runtime (`No FFmpeg inside`), pairs a `wgpu` linear-light compositor with color/audio/caption suites, and exposes **650+ engine commands** identically over the UI, `filmcraft-cli`, a JSON-lines TCP control server (`--control`), and a built-in **MCP server** (`filmcraft-cli mcp --headless`).

Dual-licensed under **MIT OR Apache-2.0** (ArtCraft brand marks in `docs/brand/` remain trademarked; bundled release fonts come from `storytold/craft-fonts` under OFL-1.1).

---

## Summary

- **Timeline, Color & Audio:** Multi-track NLE with three-point editing, ripple/roll/slip/slide/dynamic trimming on exact integer ticks (`254,016,000,000` ticks/sec), 90+ video effects and ~30 transitions, value/velocity Bezier keyframing, 32-bit float linear-light color wheels/curves/HSL secondary/scopes, OpenType titles + SRT/WebVTT/SCC captions, and ITU-R BS.1770 / EBU R128 loudness metering + DSP audio mixing.
- **Zero-FFmpeg Rust Codecs & Containers:** Custom Rust decoders/encoders for H.264/AVC (encode + decode), Apple ProRes 422 HQ (encode + decode), DNxHR (encode + decode), AAC-LC, Opus, VP8, VP9, AV1, HEVC (decode; hardware encode), MP4/MOV, Matroska/WebM, and AVI (with opt-in hardware decode/encode via VideoToolbox, Media Foundation, VA-API, NVDEC/NVENC, AMF, and Quick Sync; FFmpeg is used only as an external test oracle).
- **Timeline Interchange:** Reads/writes FCP 7 XML (`xmeml`), FCPXML 1.9–1.11, **OpenTimelineIO (`.otio`)**, CMX 3600 EDL, **AAF**, and OMF 2.0.
- **Agent & Automation Surfaces (`docs/agents.md`):** UI actions, `filmcraft-cli`, `--control <port>` JSON-lines TCP server, and `filmcraft-cli mcp` (`--headless` or live open window) all dispatch the same 650+ typed `engine.execute` commands alongside widget-level UI automation/screenshots.

---

## Best For

- Editing, grading, mixing, or captioning timelines in a permissive **MIT / Apache-2.0** Rust desktop/WASM NLE without GPL copyleft or runtime FFmpeg dependencies.
- Polishing timelines exported as `.otio` / `.fcpxml` / `.xml` / `.aaf` from automated pipelines (e.g., `kajisho5/ffmpeg-skill` `render.py --export-timeline`).
- Driving multi-track timeline assembly, color grading, audio effects, or UI screenshots programmatically via `filmcraft-cli`, `--control 9886`, or MCP.

## Avoid When

- You need production-hardened stability on Windows/Linux or unattended batch rendering of phone camera footage today (FilmCraft is **alpha**: upstream estimates ~86% feature breadth and **~56% ready for real work**, noting Windows/Linux receive far less testing than macOS and real-world camera/phone files are less tested).
- You need OpenFX video plugins or VST 3 / Audio Units audio plugins (not supported; use `acasoq-web/BananaV` for OpenFX 1.5 / VST 3).
- You need a sandboxed headless MCP server (upstream notes `filmcraft-cli mcp --headless` is not confined to folders yet) or native `.prproj` import.
- You want lightweight deterministic batch Shorts/social cutting and MP4 compliance checks (use `kajisho5/ffmpeg-skill` or `mifi/lossless-cut`).

---

## Setup

### Prebuilt Releases

Download signed Windows `.msi` / portable `.zip`, macOS `.dmg` + `filmcraft-cli`, Linux AppImage/Flatpak/deb/rpm/tarball, FreeBSD tarball, or `filmcraft-web-<ver>.zip` from [GitHub Releases](https://github.com/storytold/filmcraft/releases/latest) (verified against `SHA256SUMS.txt`):

```sh
# macOS / Linux via Homebrew
brew install --cask filmcraft
brew install filmcraft-cli
```

### Build & Run from Source

```sh
git clone https://github.com/storytold/filmcraft.git
cd filmcraft

cargo run --release -p filmcraft                           # desktop app (--demo for demo project)
cargo run --release -p filmcraft -- --control 9886         # desktop app + JSON-lines TCP control channel
cargo run --release -p filmcraft-cli -- commands           # list all 650+ engine commands
cargo run --release -p filmcraft-cli -- mcp --headless     # headless MCP server (no GUI window)

# Install CLI for MCP client registration
cargo install --path apps/filmcraft-cli --locked
```

---

## Common Commands & Windows Notes

```powershell
# Windows graphics troubleshooting if AMD drivers crash on startup
$env:WGPU_BACKEND = "vulkan"   # or "dx12"; avoid "gl" on affected AMD systems
.\filmcraft.exe
Remove-Item Env:WGPU_BACKEND
```

- **MCP modes (`docs/agents.md`):** Run `filmcraft-cli mcp` against an open window (enable **Settings › AI Integrations › Let AI agents use this window**), or `filmcraft-cli mcp --headless` without a window (currently unrestricted on local folders).
- **CI / Oracle Verification:** `cargo xtask ci` runs formatting, lints, layering rules, attribution checks, tests, and the `wasm32` web build.

---

## Project Integration

- **Files generated:** `.fcproj` project files, crash-recovery journals, `.otio` / `.fcpxml` / `.xml` / `.edl` / `.aaf` / `.omf` interchange documents, rendered MP4/MOV/MXF/WAV/GIF exports, and `%APPDATA%\FilmCraft\Logs\filmcraft.log` on Windows.
- **Files committed:** This tool note and index entries in `README.md`, `QUICK_START.md`, and `MANIFEST.json`.
- **Files ignored:** `target/`, local media footage, render caches, and exported video/audio files.
- **Required docs updates:** `README.md`, `QUICK_START.md`, and `MANIFEST.json`.

---

## Lessons Learned

- Check upstream readiness honestly before replacing FFmpeg pipelines: color grading, keys, and software export still run on CPU (hardware encode is opt-in), and Windows/Linux are less tested than macOS.
- On Windows laptops with multiple vendor GPU drivers (e.g., integrated + discrete AMD), duplicate Vulkan adapters can crash (`amdvlk64.dll` `0xc0000005`); unify GPU driver versions or override `WGPU_BACKEND` to `vulkan` / `dx12`.
- Keep folder hygiene in mind when enabling `filmcraft-cli mcp --headless`, as directory sandboxing is not implemented yet.

---

## Resources

- **GitHub Repository:** [storytold/filmcraft](https://github.com/storytold/filmcraft)
- **Website:** [getartcraft.com/apps/filmcraft](https://getartcraft.com/apps/filmcraft)
- **Agent & Architecture Docs:** [`docs/agents.md`](https://github.com/storytold/filmcraft/blob/main/docs/agents.md) · [`docs/control-protocol.md`](https://github.com/storytold/filmcraft/blob/main/docs/control-protocol.md) · [`docs/architecture.md`](https://github.com/storytold/filmcraft/blob/main/docs/architecture.md)
- **License:** MIT OR Apache-2.0

---

## Status

Status: alpha (`v0.21.1` latest release; ~86% feature breadth / ~56% ready for real work per upstream)
Stars: 20,029 on GitHub
License: MIT OR Apache-2.0
