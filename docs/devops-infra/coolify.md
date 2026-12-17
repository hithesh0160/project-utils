# Coolify (`coollabsio/coolify`)

[Coolify](https://github.com/coollabsio/coolify) is an open-source, self-hostable PaaS (alternative to Heroku, Netlify, and Vercel) for deploying applications, databases, and 360+ one-click services onto your own Linux servers, VPS instances, or Raspberry Pis over SSH.

Apache-2.0 licensed, with nothing paywalled in self-hosted mode (and an optional managed [Coolify Cloud](https://app.coolify.io) offering).

---

## Summary

Coolify runs a Dockerized control plane on your server while keeping your deployed containers and configurations standard on host Docker so workloads remain running and manageable even if you stop Coolify:

- **Application Deployments:** Build and deploy from GitHub, GitLab, Bitbucket, Gitea, or container images via **Railpack**, **Dockerfile**, or **Docker Compose**, with push-to-deploy webhooks, PR preview environments, rolling updates, and rollbacks.
- **Databases & One-Click Services:** Provision PostgreSQL, MySQL, MariaDB, MongoDB, Redis, ClickHouse, and 360+ self-hosted apps (such as n8n, monitoring tools, and auth services) with persistent volumes and scheduled backups.
- **Networking & Domains:** Integrated reverse proxy (Traefik by default) with automatic Let's Encrypt HTTPS, custom domains, and isolated Docker networks.
- **Multi-Server & Operations:** Manage unlimited remote Linux servers over SSH, inspect real-time CPU/memory metrics, container logs, web terminal, health checks, teams/RBAC, and alerts (Discord, Telegram, Slack, etc.).
- **Automation Interfaces:** Ships a **REST API**, official CLI (`coollabsio/coolify-cli`), and a built-in HTTP **MCP server** (`/mcp`) scoped by API tokens and team permissions.

---

## Best For

- Self-hosting full-stack apps, Docker Compose stacks, APIs, databases, and internal tools (like n8n or webhooks) on a VPS or home Linux server without writing custom Traefik/systemd plumbing.
- Managing multiple servers over SSH from one web dashboard with Git push-to-deploy, PR previews, backups, and automatic TLS.
- Teams or solo devs wanting an Apache-2.0 self-hosted alternative to Vercel/Heroku with REST API, CLI, and `/mcp` access for AI agents.

## Avoid When

- You only need static-site edge hosting or serverless functions with zero server maintenance (Cloudflare Pages/Workers or Vercel fit better).
- You want Kubernetes-native multi-cluster orchestration or strict declarative GitOps across hundreds of nodes.
- Your server is below practical minimums (**2 vCPU**, **2 GB RAM** minimum with **4 GB+ RAM** recommended once workloads run, and **10–30 GB** free disk on Linux AMD64/ARM64).

---

## Setup

### Self-Hosted Quick Install (Linux Server)

Review `scripts/install.sh` first, then run on a supported Linux host (AMD64 or ARM64):

```bash
curl -fsSL https://cdn.coollabs.io/coolify/install.sh | bash
```

Requirements & ports:
- **Resources:** Minimum **2 vCPU**, **2 GB RAM** (**4 GB+ recommended** since Coolify itself uses ~600 MB–1 GB), and **10–30 GB** disk space.
- **Ports:** `22` (SSH), `80`/`443` (reverse proxy HTTP/HTTPS), `8000` (initial Coolify web UI), and `6001`/`6002` (real-time websocket/terminal streams; can be closed after binding Coolify to a custom HTTPS domain).

---

## Automation Surfaces

- **REST API:** Token-authenticated API documented at [coolify.io/docs/api/overview](https://coolify.io/docs/api/overview) for triggering deploys, reading logs, and managing env vars.
- **Coolify CLI (`coollabsio/coolify-cli`):** Terminal client wrapping the REST API for CI/CD scripts and self-hosted/Cloud resource management ([docs](https://coolify.io/docs/cli/what-is-the-coolify-cli)).
- **Built-in MCP Server (`/mcp`):** Exposes structured tools, resources, and prompts over HTTP using standard team API tokens for compatible MCP clients ([docs](https://coolify.io/docs/mcp/what-is-mcp)).

---

## Project Integration

- **Files generated:** `/data/coolify/` on the host server (Docker Compose definitions, SSH keys, reverse-proxy config, and scheduled backups).
- **Files committed:** This tool note and index entries in `README.md`, `QUICK_START.md`, and `MANIFEST.json`.
- **Files ignored:** API tokens, SSH private keys, `.env` secrets, and database backups.
- **Required docs updates:** `README.md`, `QUICK_START.md`, and `MANIFEST.json`.

---

## Lessons Learned

- **Size RAM above the 2 GB floor:** Coolify's own control plane takes roughly 600 MB–1 GB of RAM; plan for 4 GB+ on hosts running databases or multi-container stacks.
- **Lock down port `8000` after setup:** Assign Coolify its own HTTPS domain behind the reverse proxy and restrict direct access to `:8000` and `:6001`/`:6002` once configured.
- **Inspect `install.sh` before piping to `bash`:** Verify Docker/firewall changes against existing host rules on shared VPS machines.

---

## Resources

- **GitHub Repository:** [coollabsio/coolify](https://github.com/coollabsio/coolify)
- **Website & Docs:** [coolify.io](https://coolify.io) · [coolify.io/docs](https://coolify.io/docs)
- **Companion Repos:** [coollabsio/coolify-cli](https://github.com/coollabsio/coolify-cli) · [coollabsio/coolify-examples](https://github.com/coollabsio/coolify-examples) · [coollabsio/coolify-docs](https://github.com/coollabsio/coolify-docs)
- **License:** Apache-2.0

---

## Status

Status: production-ready (v4.7.12 latest release, active development)
Stars: 68,405 on GitHub
License: Apache-2.0
