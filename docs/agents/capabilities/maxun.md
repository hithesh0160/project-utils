# Maxun (`getmaxun/maxun`)

[Maxun](https://github.com/getmaxun/maxun) is an open-source web data platform ("Turn Any Website Into A Structured API") for real-time scraping, crawling, web search, change monitoring, document parsing, and AI data extraction built on TypeScript and Playwright.

AGPL-3.0 licensed for self-hosting (with Docker Compose or bare-metal Node/Postgres/MinIO/Redis), plus a hosted cloud version.

---

## Summary

Maxun turns browser workflows and natural-language extraction instructions into reusable robots and structured APIs:

- **Extract (Recorder & AI Mode):** Record browser interactions into reusable extraction robots, or describe target fields in natural language (supports local/cloud Ollama via `OLLAMA_BASE_URL` / `OLLAMA_MODEL`).
- **Scrape & Crawl:** Convert full pages into Markdown or HTML, capture screenshots, and crawl entire sites.
- **Agent & Search:** Autonomous web extraction agents and search with time-based filters.
- **Monitoring & Document Parsing:** Track site changes over time with notifications, and parse structured data from documents.
- **Interfaces:** Visual dashboard, REST API, Node SDK (`getmaxun/node-sdk`), CLI, and an MCP server for AI agents.

---

## Best For

- Turning multi-step, JS-rendered websites into repeatable extraction robots without writing brittle selector scripts from scratch.
- Self-hosted scraping/crawling pipelines that need a visual dashboard, scheduling/monitoring, screenshot storage (MinIO), and an MCP/API/SDK layer.
- Teams comparing self-hosted alternatives to Firecrawl or Apify with both no-code recording and AI extraction.

## Avoid When

- You need a lightweight, zero-infrastructure local CLI scraper without Postgres, Redis, MinIO, or Docker (consider `agent-browser` or `agent-reach`).
- You cannot comply with AGPL-3.0 copyleft requirements for modified network services.
- You need a pre-built marketplace of 50,000+ platform-specific scrapers (Apify fits better).

---

## Setup

### Hosted Cloud

- App & Playground: `https://app.maxun.dev`

### Docker Compose (Self-Hosted)

```bash
git clone https://github.com/getmaxun/maxun.git
cd maxun

# Generate .env from ENVEXAMPLE (or copy ENVEXAMPLE manually)
bash docs/generate-env.sh

docker-compose up -d
```

Default endpoints:
- Frontend UI: `http://localhost:5173`
- Backend API: `http://localhost:8080`
- MinIO Console: `http://localhost:9001` (S3 endpoint on `:9000`)

### Local Setup (Without Docker)

Requires **Node.js**, **PostgreSQL**, **MinIO**, and **Redis**:

```bash
git clone https://github.com/getmaxun/maxun.git
cd maxun
cp ENVEXAMPLE .env   # Configure DB, MinIO, JWT_SECRET, ENCRYPTION_KEY, URLs

npm install
cd maxun-core && npm install && cd ..
npx playwright install --with-deps chromium

npm run start
```

---

## Common Commands & Configuration

Key environment variables from `ENVEXAMPLE` / `SETUP.md`:

```bash
# Ports & URLs (VITE_* must match BACKEND_URL / PUBLIC_URL)
BACKEND_PORT=8080
FRONTEND_PORT=5173
BACKEND_URL=http://localhost:8080
PUBLIC_URL=http://localhost:5173
VITE_BACKEND_URL=http://localhost:8080
VITE_PUBLIC_URL=http://localhost:5173

# Browser service & Ollama AI extraction
BROWSER_WS_PORT=3001
BROWSER_HEALTH_PORT=3002
BROWSER_SERVICE_TOKEN=<openssl rand -hex 32>
OLLAMA_BASE_URL=http://host.docker.internal:11434
OLLAMA_MODEL=

# Security & telemetry
ALLOW_PRIVATE_NAVIGATION_URLS=false   # Keep false to block SSRF to localhost/RFC1918/169.254.169.254
MAXUN_TELEMETRY=true                  # Set false to disable anonymous telemetry
```

Additional surfaces documented upstream:
- Node SDK: `https://github.com/getmaxun/node-sdk`
- CLI & API Reference: `https://docs.maxun.dev/category/cli`, `https://docs.maxun.dev/category/api-reference`
- MCP Integration: `https://docs.maxun.dev/category/mcp`

---

## Project Integration

- **Files generated:** Local `.env` file, Docker volumes (Postgres data, MinIO screenshot/file buckets).
- **Files committed:** This tool note and index entries in `README.md` and `MANIFEST.json`.
- **Files ignored:** `.env` containing `JWT_SECRET`, `ENCRYPTION_KEY`, `BROWSER_SERVICE_TOKEN`, MinIO/DB credentials, and OAuth secrets.
- **Required docs updates:** `README.md` and `MANIFEST.json`.

---

## Lessons Learned

- Set `BROWSER_SERVICE_TOKEN` in non-local deployments so the browser service only exposes its CDP control endpoint to authenticated backend calls.
- Maxun blocks loopback/private/cloud-metadata URLs in the server (`ALLOW_PRIVATE_NAVIGATION_URLS=false`), but DNS rebinding or HTTP redirects inside the browser container require firewall/egress rules blocking private IP ranges on multi-tenant hosts.
- `VITE_BACKEND_URL` and `VITE_PUBLIC_URL` must match `BACKEND_URL` and `PUBLIC_URL` or frontend-to-backend requests fail.

---

## Resources

- **GitHub Repository:** [getmaxun/maxun](https://github.com/getmaxun/maxun)
- **Website & Docs:** [maxun.dev](https://www.maxun.dev) · [docs.maxun.dev](https://docs.maxun.dev)
- **Node SDK:** [getmaxun/node-sdk](https://github.com/getmaxun/node-sdk)
- **License:** AGPL-3.0

---

## Status

Status: production-ready (active development)
Stars: 18.6k on GitHub
License: AGPL-3.0
