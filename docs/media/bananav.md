# BananaV (`acasoq-web/BananaV`)

[BananaV](https://github.com/acasoq-web/BananaV) is a free, open-source non-linear video editor (NLE) written from scratch in Rust (`egui` + `wgpu`) for Windows, Linux, and macOS (experimental). It pairs a track-based timeline, GPU effects, ACES 1.3 color management, OpenFX 1.5, and VST 3 plugin hosts with a JSON CLI (`bananav-cli`) and a built-in **MCP server** for AI agents.

GPL-3.0-or-later licensed.

---

## Summary

BananaV provides full NLE capabilities alongside scriptable/agent control:

- **Track-Based NLE:** Video and audio tracks, ripple editing, fades/crossfades, takes, multicam, keyframes, envelopes, markers/regions, 2D/3D track motion, masks, optical-flow slow motion & stabilization.
- **GPU Effects & Color:** 267 effects/generators/transitions in v0.4.0 (including 147 video effects, 38 generators, 82 transitions / GL Transitions) rendered on `wgpu` (Direct3D 12, Vulkan, OpenGL), plus color wheels/curves/HSL, `.cube` LUTs, video scopes, and ACES 1.3 OpenColorIO.
- **Audio & Plugins:** 51 built-in audio effects, mixing busses, 5.1 surround panning, auto ducking, EBU R 128 loudness meters, beat/tempo detection, **OpenFX 1.5** video host (`BananaV.ofx` also built for other hosts), and **VST 3** audio host.
- **Project Interchange:** Reads/exports `.bvproj`, `.veg` (Vegas), EDL, Final Cut Pro 7 XML, FCPXML, and OpenTimelineIO (`.otio`, `.otioz`, `.otiod`).
- **CLI & MCP Server (`docs/agents.md`):** Headless (`bananav mcp`) or live-window (`--live` over `127.0.0.1` with interactive **Allow** gate for saving/rendering) access to project, timeline, effect, preview frame, render, undo/redo, and JSON Patch (`patch_project`) tools.

---

## Best For

- Free, open-source desktop NLE editing on Windows/Linux with OpenFX 1.5, VST 3, ACES color, and `.veg` / `.otio` / `.fcpxml` interchange.
- Letting AI agents (Claude Desktop, Claude Code, etc.) inspect frames (`preview_frame`), build/edit multi-track timelines, apply effects/keyframes, and render via MCP or `bananav-cli` JSON scripts.
- Reusing BananaV's effects inside other OpenFX hosts via `BananaV.ofx`.

## Avoid When

- You need 1.0 stability for mission-critical client work (currently v0.4.x pre-1.0; save often, and macOS builds are marked experimental/untested on author Macs).
- You need fast lossless stream-copy cutting without timeline rendering (use `mifi/lossless-cut` or `kajisho5/ffmpeg-skill`).

---

## Setup

### Prebuilt Releases

Download from [GitHub Releases](https://github.com/acasoq-web/BananaV/releases) (requires a GPU supporting Direct3D 12, Vulkan, or OpenGL; builds are currently unsigned):
- **Windows 10/11 (x64, ARM64):** `BananaV-…-windows-*-setup.exe` or portable `.zip` (`bananav-cli.exe` sits alongside `BananaV.exe`).
- **Linux (glibc 2.35+, x64, ARM64):** `BananaV-…-linux-*.AppImage` (`chmod +x` and run).
- **macOS 11+ (Universal DMG, experimental):** drag to Applications.

### Build from Source

Requires **Rust 1.95+** (on Linux also `libasound2-dev pkg-config libclang-dev libavcodec-dev libavformat-dev libavutil-dev libswscale-dev libswresample-dev`):

```bash
git clone https://github.com/acasoq-web/BananaV.git
cd BananaV
cargo run --release -p bananav
```

### Connect AI Agent (MCP)

```bash
# Claude Code (live mode connects to open window when Options > BananaV Mods > AI agents (MCP) is enabled)
claude mcp add bananav -- "C:\Users\you\AppData\Local\Programs\BananaV\BananaV.exe" mcp --live
```

Claude Desktop `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "bananav": {
      "command": "C:\\Users\\you\\AppData\\Local\\Programs\\BananaV\\BananaV.exe",
      "args": ["mcp", "--live"]
    }
  }
}
```

Omit `"--live"` to let the agent edit headless projects without touching your open window or settings.

---

## Common Commands (`bananav-cli`)

On Windows use `bananav-cli.exe`; on Linux/macOS pass subcommands directly to `bananav` / the AppImage:

```bash
bananav-cli info "C:\Projects\trip.bvproj"
bananav-cli templates
bananav-cli effects --kind video --search blur
bananav-cli tools                                 # JSON Schema for all CLI/MCP tools

# Edit & persist (--save required in non-live mode)
bananav-cli call add_marker "C:\Projects\trip.bvproj" --args "{\"at\": 12.5, \"name\": \"Beach\"}" --save
bananav-cli run script.json "C:\Projects\trip.bvproj" --save

# Export frame & render
bananav-cli frame "C:\Projects\trip.bvproj" "C:\Renders\cover.png" --at 3 --width 1280
bananav-cli render "C:\Projects\trip.bvproj" "C:\Renders\trip.mp4"
```

---

## Project Integration

- **Files generated:** `.bvproj` project files, rendered MP4/MOV/audio/image outputs, and exported `.veg` / `.otio` / `.xml` / `.fcpxml` / `.edl` timelines.
- **Files committed:** This tool note and index entries in `README.md` and `MANIFEST.json`.
- **Files ignored:** Rendered video outputs and local media caches.
- **Required docs updates:** `README.md` and `MANIFEST.json`.

---

## Lessons Learned

- In non-live CLI calls (`call` / `run`), changes are discarded unless `--save` is passed.
- In `run <script.json>`, steps are independent (IDs created in step 1 aren't automatically carried to step 2; use MCP or separate `call` invocations when chaining dynamic IDs).
- `patch_project` expects JSON Patch over `project_json` where time units are **ticks (`254,016,000,000` ticks per second)** rather than seconds, whereas high-level MCP/CLI tools use seconds.
- Audio effects and VST plugins animate via envelopes, while video effects animate via `set_effect` keyframes (`at`).

---

## Resources

- **GitHub Repository:** [acasoq-web/BananaV](https://github.com/acasoq-web/BananaV)
- **Website:** [bananav-editor.github.io](https://bananav-editor.github.io/)
- **Agent & CLI Guide:** [`docs/agents.md`](https://github.com/acasoq-web/BananaV/blob/main/docs/agents.md) · [`docs/architecture.md`](https://github.com/acasoq-web/BananaV/blob/main/docs/architecture.md)
- **License:** GPL-3.0-or-later

---

## Status

Status: pre-1.0 alpha/beta (v0.4.0 active development)
Stars: 354 on GitHub
License: GPL-3.0-or-later
