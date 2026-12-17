# OpenCut (`opencut-app/opencut`)

[OpenCut](https://github.com/opencut-app/opencut) is a free, open-source video editor ("The open-source CapCut alternative") currently undergoing a ground-up rewrite onto a shared Rust core targeting web, desktop, and mobile from one codebase, with planned Editor API, plugin system, MCP server, headless batch mode, and in-editor scripting.

MIT licensed.

---

## Summary

`opencut-app/opencut` is the next-generation rewrite repository (`new.opencut.app`), while the usable classic web release currently lives in [`opencut-app/opencut-classic`](https://github.com/opencut-app/opencut-classic) (`opencut.app`):

- **Architecture Direction (Rewrite):**
  - Cross-platform **Rust core** (`crates/`) backing web (`apps/web`), API, desktop, and mobile apps (`apps/`).
  - **First-class third-party plugins** via a plugin-first architecture.
  - **Automation & AI Agents:** Planned Editor API, **MCP server**, **headless mode** for batch rendering/automation, and an in-editor scripting tab.
- **Monorepo Tooling:** Orchestrated with `moon` (`moon.yml`) and `proto` (`.prototools`) + `Cargo.toml` / `bunfig.toml`.

---

## Best For

- Tracking or evaluating the upcoming Rust-backed open-source CapCut alternative with planned MCP, headless rendering, and plugin support.
- Using `opencut-app/opencut-classic` ([opencut.app](https://opencut.app)) when you want a browser-based open-source CapCut-style editor today.

## Avoid When

- You need a stable, production-ready open-source NLE or agent-driven video editor today (the `opencut` rewrite is actively under architectural construction and not yet accepting outside PRs; reach for `opencut-classic`, `acasoq-web/BananaV`, `mifi/lossless-cut`, or `kajisho5/ffmpeg-skill` instead).
- You need lossless stream-copy trimming (use LosslessCut or `ffmpeg-skill`).

---

## Setup

### Hosted

- Current usable classic app: `https://opencut.app` ([`opencut-app/opencut-classic`](https://github.com/opencut-app/opencut-classic))
- Rewrite preview: `https://new.opencut.app`

### Local Development (Rewrite Repo)

Install [`proto`](https://moonrepo.dev/proto):

```bash
# Linux, macOS, WSL
bash <(curl -fsSL https://moonrepo.dev/install/proto.sh)
```

```powershell
# Windows (PowerShell)
irm https://moonrepo.dev/install/proto.ps1 | iex
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned   # if shims fail to run
```

From the repository root:

```bash
git clone https://github.com/opencut-app/opencut.git
cd opencut

# Install toolchain versions pinned in .prototools
proto use

# Start individual targets
moon run web:dev       # http://localhost:5173
moon run api:dev       # http://localhost:8787
moon run desktop:dev   # see apps/desktop/README.md
```

---

## Project Integration

- **Files generated:** Local build/dev artifacts via `moon`, `cargo`, and `bun` when developing locally.
- **Files committed:** This tool note and index entries in `README.md` and `MANIFEST.json`.
- **Files ignored:** `.env` (from `.env.example`), `node_modules/`, `target/`, `.moon/cache/`.
- **Required docs updates:** `README.md` and `MANIFEST.json`.

---

## Lessons Learned

- Check the README status before integrating: `opencut-app/opencut` is in an active ground-up rewrite, so do not confuse `main` with the classic release (`opencut-app/opencut-classic`).
- Outside code contributions are paused while the rewrite architecture stabilizes; follow Discord or GitHub issues for plugin/MCP API readiness.

---

## Resources

- **GitHub Repository (Rewrite):** [opencut-app/opencut](https://github.com/opencut-app/opencut)
- **Classic Release:** [opencut-app/opencut-classic](https://github.com/opencut-app/opencut-classic) · [opencut.app](https://opencut.app)
- **License:** MIT

---

## Status

Status: rewrite in progress (use `opencut-classic` for current production use)
Stars: 100.4k on GitHub
License: MIT
