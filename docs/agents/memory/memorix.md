# Memorix

Source: https://github.com/AVIDS2/memorix

## Summary

Memorix is a local-first memory layer for coding agents. It shares project context through MCP and can capture lifecycle events through agent-specific plugins and hooks.

## Best For

- Carrying project context between Codex and other supported coding agents.
- Retrieving prior decisions, discoveries, and problem fixes during a new session.
- Capturing useful session events without treating every command or edit as durable memory.

## Avoid When

- Project policy does not allow agent context or file activity to be stored.
- A short task does not benefit from persistent memory.
- The user expects a portable, repository-only setup: Codex's supported Memorix integration is installed at user scope.

## Setup

Install the CLI and initialize its user-level defaults:

```bash
npm install -g memorix
memorix init --global
```

Install the Codex plugin:

```bash
memorix setup --agent codex --global
```

Restart Codex so it loads the plugin. If Codex prompts for plugin hook trust, inspect the Memorix hooks in `/hooks` and approve them there. Check the plugin state with `codex plugin list` and the Memorix integration with `memorix doctor agents --agent codex --scope global`.

Codex setup installs a user-level Personal marketplace plugin that owns the MCP server, skills, and lifecycle hooks. It intentionally leaves project `.codex` configuration alone. Do not add another `memorix` MCP entry beside the plugin; that can register the same server twice.

For Kiro, use `memorix setup --agent kiro --global` on each machine. The existing `.kiro/hooks/memorix.json` in this checkout calls `C:\Users\hites\.memorix\kiro-hook.mjs`, so it is specific to this Windows installation.

## Common Commands

```bash
memorix status
memorix doctor agents --agent codex --scope global
memorix repair agents --agent codex --scope global
codex plugin list
```

## Project Integration

- Files generated: the Codex plugin, skills, and hook package are installed per user, outside this repository.
- Files committed: this tool note and its README/manifest index entries; Codex's user plugin configuration is not committed.
- Files ignored: the user's Memorix database and other local state under `~/.memorix`.
- Required docs updates: `README.md` and `MANIFEST.json`.

## Lessons Learned

- Codex Memorix hooks come from the user-level plugin; a project `.codex/hooks.json` is not the supported Memorix setup.
- Hook definitions may require a one-time user trust review in Codex.
- The repository's Kiro hook example has a machine-specific path and should not be copied into other environments.

## Status

Status: supported through Memorix's Codex plugin. Hook execution starts after the user reviews and trusts the plugin hooks.
