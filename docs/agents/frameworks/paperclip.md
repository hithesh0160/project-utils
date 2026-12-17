# Paperclip (`paperclipai/paperclip`)

[Paperclip](https://github.com/paperclipai/paperclip) is an open-source orchestration control plane for teams of AI agents ("If OpenClaw is an employee, Paperclip is the company"). Built with a Node.js server, React UI, and embedded PostgreSQL, it lets you hire and coordinate heterogeneous coding and operational agents under org charts, goals, budgets, approval gates, and scheduled routines.

MIT licensed, self-hosted, no Paperclip account required.

---

## Summary

Paperclip replaces ad-hoc terminal tabs and scattered scripts with an organization-level control plane across four pillars:

- **Agentic Task Manager:** Ticket-based issues linked to company/project/goal ancestry, atomic task checkout with execution locks, blocker dependencies, threaded comments, revisioned document artifacts, and review gates.
- **Org Chart & Governance:** Mixed human + agent hierarchies, role/permission boundaries, scoped secrets, approval workflows for hires and strategies, and connected-app action policies (`Allowed`, `Ask first`, or `Off`).
- **Heartbeat Execution & Routines:** DB-backed wakeup queue with coalescing, workspace/worktree isolation, persistent session resume across runs, and recurring routines triggered by cron, webhooks, or API.
- **Skills Studio & Portability:** Shared org-wide skills with saved test inputs and version history, ready-made team templates, multi-organization isolation in one deployment, and export/import company packages (`companies.sh`).

**Supported agent harnesses:** OpenClaw, Claude Code, Codex, Cursor (+ Cursor Cloud), Gemini CLI, OpenCode, Pi, Hermes (+ Gateway), Grok Build, Kimi Code, plus custom CLI, HTTP/webhook, and external adapter plugins.

---

## Best For

- Coordinating multiple AI coding and operational agents (e.g., Claude Code, Codex, OpenClaw) toward shared project goals instead of babysitting separate terminal tabs.
- Enforcing token/spend budgets with warning thresholds and hard stops across organizations, agents, and projects.
- Running recurring agent schedules (support, research, reporting, PR triage) with durable audit logs and approval gates.
- Keeping persistent ticket threads, session state, artifacts, and scoped credentials attached across restarts.

## Avoid When

- You only run a single ad-hoc coding session and want zero server/dashboard overhead.
- You need a low-level single-agent library or prompt framework rather than an organizational control plane.
- You want a lightweight chat wrapper (Paperclip is built around tasks, governance, and org hierarchies).

---

## Setup

### Prerequisites

- **Node.js 24.11+**
- **pnpm 9.15+** (when running from source)
- Local Claude / Codex subscription sign-in also uses Python 3 and the corresponding provider CLI; building the native Paperclip Runner from source uses a Rust toolchain (or `PAPERCLIP_RUNNER_BINARY`).

### Quickstart via npx (Recommended)

```bash
# Local trusted loopback mode (persists config/data locally)
npx paperclipai@latest onboard --yes

# Authenticated remote-network presets
npx paperclipai@latest onboard --yes --bind lan
npx paperclipai@latest onboard --yes --bind tailnet

# Reconfigure existing instance
npx paperclipai configure
```

> If a private `~/.npmrc` registry causes `E404`, force the public npm registry: `npx --registry https://registry.npmjs.org paperclipai@latest onboard --yes`.

### Isolated Test Drive

```bash
ANTHROPIC_API_KEY=... npx paperclipai test-drive
OPENAI_API_KEY=... npx paperclipai test-drive --harness codex
OPENROUTER_API_KEY=... npx paperclipai test-drive --harness opencode --model openrouter/anthropic/claude-sonnet-4.5
```

### From Source

```bash
git clone https://github.com/paperclipai/paperclip.git
cd paperclip
pnpm install
pnpm dev
```

Starts the UI and API at `http://localhost:3100` with an embedded PostgreSQL database created automatically.

---

## Common Commands

```bash
# Development & runtime
pnpm dev              # Full dev (API + UI, watch mode)
pnpm dev:once         # Full dev without file watching
pnpm dev:server       # Server only
pnpm dev:mobile       # Prebuilt UI on :3101 (proxies /api -> :3100)
pnpm build            # Build all packages
pnpm typecheck        # Type check workspace
pnpm test             # Vitest suite (fast default)
pnpm test:e2e         # Playwright browser suite
pnpm db:generate      # Generate DB migration
pnpm db:migrate       # Apply DB migrations

# Disable anonymous usage telemetry (enabled by default)
export PAPERCLIP_TELEMETRY_DISABLED=1
# or DO_NOT_TRACK=1, CI=true, or telemetry.enabled: false in config
```

---

## Project Integration

- **Files generated:** Local Paperclip instance data directory, embedded PostgreSQL state, and exported company packages (when using portability export).
- **Files committed:** This tool note and index entries in `README.md`, `MANIFEST.json`, and `QUICK_START.md`.
- **Files ignored:** `.env` files, local instance data directories, and secret references.
- **Required docs updates:** `README.md` and `MANIFEST.json`.

---

## Lessons Learned

- Check telemetry settings if running in sensitive environments: telemetry is enabled by default unless `PAPERCLIP_TELEMETRY_DISABLED=1`, `DO_NOT_TRACK=1`, `CI=true`, or `telemetry.enabled: false` is set.
- Review exported company portability packages before sharing: referenced secret values are omitted, but plain environment values and local paths can remain.
- Budget hard-stops rely on recorded spend; in-flight runs and delayed usage reporting can slightly delay a stop.
- Mentioning an agent in a thread alone does not wake or assign work — assign tasks or configure heartbeat/routine triggers explicitly.

---

## Resources

- **GitHub Repository:** [paperclipai/paperclip](https://github.com/paperclipai/paperclip)
- **Website & Docs:** [paperclip.ing](https://paperclip.ing) · [docs.paperclip.ing](https://docs.paperclip.ing)
- **Plugins Directory:** [awesome-paperclip](https://github.com/gsxdsm/awesome-paperclip)
- **License:** MIT

---

## Status

Status: production-ready (active development)
Stars: 121.4k on GitHub
License: MIT
