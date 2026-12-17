# LosslessCut (`mifi/lossless-cut`)

[LosslessCut](https://github.com/mifi/lossless-cut) is a cross-platform, open-source FFmpeg GUI, CLI, and HTTP API for ultra-fast lossless trimming, cutting, merging, and remuxing of video, audio, and subtitle files without re-encoding.

GPL-2.0 licensed, free manual downloads on GitHub Releases (with optional paid store builds on Mac App Store / Microsoft Store / Snap Store).

---

## Summary

LosslessCut performs direct stream copy via FFmpeg (`-c copy`) so large camera, GoPro, drone, and screen recordings can be rough-cut in seconds with zero generation loss:

- **Lossless Cut & Merge:** Trim and extract segments losslessly in seconds, or merge segments/files with matching codecs without re-encoding.
- **Track & Container Operations:** Add, remove, replace, or extract video, audio, and subtitle tracks; remux containers (e.g., MKV → MP4) cleanly.
- **Detection & Markers:** Detect scene changes, black frames, and silence; manage segments, markers, tags, and chapters with CSV / EDL / chapter import & export.
- **Metadata & Frame Export:** Edit metadata and rotation tags, capture full-resolution snapshots, and open formats unsupported by HTML5 `<video>` via automatic FFmpeg-assisted playback.
- **Automation Surfaces:** Ships both a CLI and a local HTTP API alongside keyboard-driven desktop workflows.

---

## Best For

- Rough-cutting large raw camera, GoPro, drone, or OBS files in seconds without spending minutes re-encoding or losing quality.
- Remuxing containers (MKV → MP4), extracting/replacing audio or subtitle tracks, and splitting files by silence, scenes, or chapters.
- Visual keyframe/cut verification before or alongside automated FFmpeg workflows.

## Avoid When

- You need non-linear multi-track compositing, color grading, keyframes, or visual effects (use BananaV or OpenCut).
- You need frame-accurate cuts on non-keyframes without re-encoding (lossless stream copies always snap to keyframes; use `kajisho5/ffmpeg-skill` `cut.py --accurate` or `--smart` when frame accuracy is required).
- You want an AI-agent-native editing skill (use `kajisho5/ffmpeg-skill` or `acasoq-web/BananaV` MCP).

---

## Setup

### Official Downloads (Free)

Download from [GitHub Releases](https://github.com/mifi/lossless-cut/releases):
- **Windows:** `LosslessCut-win-x64.7z` (Windows 10+; Windows 7/8/8.1 unsupported after v3.50.0; APPX unsupported)
- **macOS:** `LosslessCut-mac-x64.dmg` (Intel) or `LosslessCut-mac-arm64.dmg` (Apple Silicon; PKG unsupported)
- **Linux:** `LosslessCut-linux-x64.tar.bz2`, `LosslessCut-linux-x86_64.AppImage`, or `LosslessCut-linux-arm64.tar.bz2`

App stores (auto-updating):
- Mac App Store / Microsoft Store / Linux Snap (`sudo snap install losslesscut`).

---

## Common Surfaces & Documentation

- **Getting Started & Full Docs:** `https://losslesscut.app/docs/getting-started`
- **Features & Use Cases:** `https://losslesscut.app/docs/features`
- **Recipe Cookbook:** `https://losslesscut.app/docs/recipes`
- **CLI Reference:** `https://losslesscut.app/docs/cli`
- **HTTP API Reference:** `https://losslesscut.app/docs/api`

---

## Project Integration

- **Files generated:** Lossless output files, optional project CSV / LLC / EDL / chapter files next to source media.
- **Files committed:** This tool note and index entries in `README.md` and `MANIFEST.json`.
- **Files ignored:** Large raw media assets and exported video/audio cuts.
- **Required docs updates:** `README.md` and `MANIFEST.json`.

---

## Lessons Learned

- Lossless cutting relies on keyframe boundaries (`-c copy`), so cuts start/end on the nearest keyframe unless re-encoding is used.
- For codecs Chromium's HTML5 player cannot decode natively (e.g., some ProRes/HEVC/raw formats), LosslessCut converts a preview or plays via FFmpeg-assisted playback while still exporting losslessly from the original file.
- Use official GitHub Releases or official store listings — unofficial third-party mirrors/packagers are not maintained by the author.

---

## Resources

- **GitHub Repository:** [mifi/lossless-cut](https://github.com/mifi/lossless-cut)
- **Website & Docs:** [losslesscut.app](https://losslesscut.app)
- **License:** GPL-2.0

---

## Status

Status: production-ready (mature, widely adopted)
Stars: 47.0k on GitHub
License: GPL-2.0
