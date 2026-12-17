# Project Utils

This repository collects reusable notes, workflows, prompts, and evaluation checklists for tools that help understand, document, and maintain software projects.

Use it for utilities such as AI agents, LLM inference optimization, test automation, codebase analysis, and development workflows.

## Repository Map

### Core Files
- `AGENTS.md` - Agent entry point with repo layout, navigation rules, and content conventions.
- `QUICK_START.md` - Fast entry point for AI agents with common queries and example workflows.
- `MANIFEST.json` - Structured index with tags, use cases, and tool relationships for programmatic access.

### AI Agents (`docs/agents/`)

#### Agent Frameworks (`docs/agents/frameworks/`)
Agent orchestration, execution control, and workspaces.

- `docs/agents/frameworks/crewai-llm-hooks.md` - CrewAI LLM Hooks for intercepting and controlling language model interactions.
- `docs/agents/frameworks/get-shit-done.md` - Get Shit Done (`gsd-build/get-shit-done` / `open-gsd/gsd-core`) spec-driven framework to eliminate context rot.
- `docs/agents/frameworks/different-ai-openwork.md` - OpenWork (`different-ai/openwork`) local-first desktop application and agent workspace.
- `docs/agents/frameworks/paperclip.md` - Paperclip (`paperclipai/paperclip`) open-source orchestration control plane for teams of AI agents with org charts, budgets, heartbeats, and governance.

#### Agent Memory (`docs/agents/memory/`)
Memory engines, knowledge graphs, and context management.

- `docs/agents/memory/garrytan-gbrain.md` - GBrain (`garrytan/gbrain`) AI agent memory engine with self-wiring typed knowledge graphs by Garry Tan.
- `docs/agents/memory/topoteretes-cognee.md` - Cognee (`topoteretes/cognee`) AI memory engine with hybrid vector search and semantic knowledge graphs.
- `docs/agents/memory/llm-wiki.md` - LLM Wiki (`Oshayr/LLM-Wiki`) plugin for autonomous knowledge management, research-on-miss, and local web UI.
- `docs/agents/memory/memorix.md` - Memorix cross-agent project memory through MCP and Codex lifecycle hooks.
- `docs/agents/memory/ultracontext.md` - Shared context infrastructure for AI agents and coding sessions.

#### Agent Skills (`docs/agents/skills/`)
Skill systems, registries, and procedural knowledge.

- `docs/agents/skills/skills-sh.md` - Skills.sh (`vercel-labs/skills`) open-source package manager and registry for AI agent skills.
- `docs/agents/skills/unlazy.md` - unlazy (`Leonxlnx/unlazy`) anti-laziness skill using Depth Tree method with gate-based verification.
- `docs/agents/skills/voltagent-awesome-openclaw-skills.md` - Awesome OpenClaw Skills (`VoltAgent/awesome-openclaw-skills`) curated index of 5,000+ agent skills.
- `docs/agents/skills/huggingface-upskill.md` - Hugging Face Upskill (`huggingface/upskill`) skill generation, distillation, and evaluation tool.
- `docs/agents/skills/dietrichgebert-ponytail.md` - Ponytail (`DietrichGebert/ponytail`) anti-over-engineering decision ladder skill for AI agents.
- `docs/agents/skills/jakeschincariol-youtube-agent-skill.md` - YouTube Agent Skill (`Jakeschincariol/youtube-agent-skill`) eleven Claude skills that run a YouTube channel: scripts off hook formulas, title/thumbnail linting, retention, edits, Shorts, and virality.
- `docs/agents/skills/juneyaooo-rea-video.md` - rea-video (`JuneYaooo/rea-video`) shot-by-shot video reverse-engineering CLI and agent skill outputting layered `VIDEO.md` breakdowns, forensics, and remake plans.
- `docs/agents/skills/kajisho5-ffmpeg-skill.md` - ffmpeg-skill (`kajisho5/ffmpeg-skill`) 41 Python stdlib FFmpeg tools with a parser-derived SPEC contract and MCP server for coding agents.
- `docs/agents/skills/soumatheusgomes-editonny.md` - editonny (`soumatheusgomes/editonny`) conversational local video editing skill for Claude Code and Codex with pause cutting, captions, reframing, and motion scenes.
- `docs/agents/skills/erkamyaman-rea-games.md` - rea-games (`erkamyaman/rea-games`) deterministic game reverse-engineering skill (`GAME.md`) and multi-engine clean-room verification harness.

#### Agent Capabilities (`docs/agents/capabilities/`)
Agent tools, capabilities, and specialized functions.

- `docs/agents/capabilities/agent-browser.md` - Agent Browser (Vercel Labs) fast native Rust CLI for AI agent browser automation with MCP support.
- `docs/agents/capabilities/agent-reach.md` - Agent Reach CLI for reading and searching Twitter, Reddit, YouTube, GitHub, and more.
- `docs/agents/capabilities/apify.md` - Apify full-stack web scraping platform with 53,000+ Actors for platform-specific scraping and serverless automation.
- `docs/agents/capabilities/autoresearch.md` - Autoresearch (`karpathy/autoresearch`) autonomous ML research loop and experiment framework by Andrej Karpathy.
- `docs/agents/capabilities/firecrawl.md` - Firecrawl API-first web context platform for AI agents converting web pages to LLM-ready markdown.
- `docs/agents/capabilities/maxun.md` - Maxun (`getmaxun/maxun`) open-source web data platform for Playwright-based extraction, crawling, search, monitoring, and MCP access.
- `docs/agents/capabilities/microsoft-agent-lightning.md` - Agent Lightning (`microsoft/agent-lightning`) RL & prompt optimization framework for AI agents.

### LLM Inference (`docs/llm-inference/`)
LLM serving optimization, routing, and caching techniques.

- `docs/llm-inference/kv-caching.md` - KV (Key-Value) caching fundamentals for optimizing transformer inference by storing attention states.
- `docs/llm-inference/paged-attention.md` - PagedAttention memory optimization for LLM inference with block-based KV cache management.
- `docs/llm-inference/omniroute.md` - AI gateway notes for one endpoint, routing, fallback, MCP, and model providers.

### Testing (`docs/testing/`)
Test automation frameworks across languages.

- `docs/testing/allure-reports.md` - Allure test report generation and publishing.
- `docs/testing/appium-android.md` - Android Appium test workflow.
- `docs/testing/docker-test-runners.md` - Dockerized test execution patterns.
- `docs/testing/java-selenium-testng.md` - Maven, Selenium, and TestNG automation setup.
- `docs/testing/playwright.md` - Playwright browser automation and MCP notes.
- `docs/testing/python-fastapi-pytest.md` - Python service and testing stack notes.

### UI Components (`docs/ui-components/`)
Frontend UI libraries and animation.

- `docs/ui-components/animate-ui.md` - Animate UI (`imskyleen/animate-ui`) animated React component library with shadcn/ui integration.
- `docs/ui-components/inspira-ui.md` - Inspira UI (`unovue/inspira-ui`) Vue 3 & Nuxt 3 component library porting Aceternity & Magic UI.
- `docs/ui-components/lenis-smooth-scroll.md` - Lenis smooth scroll library setup, options, React adapter, and GSAP integration.

### DevOps & Infrastructure (`docs/devops-infra/`)
CI/CD, notifications, and infrastructure.

- `docs/devops-infra/github-actions.md` - CI, scheduled jobs, artifacts, and repo automation patterns.
- `docs/devops-infra/telegram-automation.md` - Telegram bot notifications from scripts and CI.
- `docs/devops-infra/digitalplatdev-freedomain.md` - FreeDomain (`DigitalPlatDev/FreeDomain`) open-source free domain registration and DNS service.
- `docs/devops-infra/coolify.md` - Coolify (`coollabsio/coolify`) self-hostable Apache-2.0 PaaS for deploying apps, databases, and 360+ services over SSH with automatic HTTPS, CLI, and `/mcp`.

### Development Stacks (`docs/dev-stacks/`)
Complete development stacks.

- `docs/dev-stacks/react-vite-capacitor.md` - React, Vite, Capacitor, Firebase app workflow.
- `docs/dev-stacks/karpathy-nanochat.md` - nanochat (`karpathy/nanochat`) full-stack single-GPU ChatGPT training harness by Andrej Karpathy.

### Analysis & Documentation (`docs/analysis-docs/`)
Tools for understanding and documenting codebases.

- `docs/analysis-docs/graphify.md` - Graphify setup, commands, and project workflow notes.
- `docs/analysis-docs/neilsonnn-image-blaster.md` - Image Blaster (`neilsonnn/image-blaster`) image-to-3D-world generative pipeline for Claude Code.

### Media & Voice (`docs/media/`)
Video editing, lossless cutting, and local voice/TTS tools.

- `docs/media/lossless-cut.md` - LosslessCut (`mifi/lossless-cut`) cross-platform FFmpeg GUI, CLI, and HTTP API for lossless video and audio cutting and remuxing.
- `docs/media/opencut.md` - OpenCut (`opencut-app/opencut`) open-source CapCut alternative rewriting onto a shared Rust core with planned plugins and MCP.
- `docs/media/bananav.md` - BananaV (`acasoq-web/BananaV`) Rust non-linear video editor with GPU effects, OpenFX 1.5 and VST 3 hosts, `bananav-cli`, and MCP server.
- `docs/media/filmcraft.md` - FilmCraft (`storytold/filmcraft`) pure-Rust NLE (`MIT OR Apache-2.0`) with custom zero-FFmpeg codecs, OTIO/AAF/FCPXML interchange, `filmcraft-cli`, TCP `--control`, and MCP server.
- `docs/media/voicestudio.md` - VoiceStudio (`debpalash/voicestudio`) local-first ElevenLabs alternative for voice cloning, voice design, dubbing, transcription, REST API, and MCP.
- `docs/media/audio8-tts.md` - Audio8 TTS (`Edge0-AI/Audio8_TTS`) compact 0.6B and 0.1B zero-shot voice cloning TTS models with PyTorch, ONNX, `llama.cpp`/GGUF, and SGLang Omni runtimes.

### Mobile & Android (`docs/mobile/`)
Android utilities, web-app wrappers, and on-device mobile tools.

- `docs/mobile/wrappli.md` - Wrappli (`arikw/wrappli`) open-source Android app that compiles and signs standalone isolated WebView APKs from any website directly on Android 10+.
- `docs/mobile/apkstart.md` - ApkStart (`RoutineMiku/apkstart`) Windows 10/11 x64 Android APK runner wrapping an isolated Android 14 QEMU runtime into native desktop windows and shortcuts.

### Resources (`docs/resources/`)
Meta-resources, catalogs, and evaluation checklists.

- `docs/resources/free-for-dev.md` - Free for Dev (`free-for.dev`) curated catalog of SaaS, PaaS, DBaaS, and APIs with free tiers.
- `docs/resources/tool-evaluation.md` - Checklist for deciding whether a tool is worth keeping.

### Prompts & Templates
- `prompts/get-shit-done.md` - Prompts for planning, unblocking, and finishing work.
- `prompts/graphify-analysis.md` - Reusable prompts for graph-based codebase analysis.
- `templates/gsd-plan.md` - Template for a focused execution plan.
- `templates/tool-note.md` - Standard template for documenting a new utility.
- `templates/project-knowledge-map.md` - Template for recording how a project is documented.

### AI Job Search (`ai-job-search/`)

An AI-powered job application framework built on Claude Code. It evaluates job postings, tailors CVs, drafts cover letters, and prepares interview materials.

- [Project README and user guide](ai-job-search/README.md)
- [Setup instructions](ai-job-search/SETUP.md)
- [Upstream repository](https://github.com/ai-job-search-dev/ai-job-search)

<details>
<summary>Complete tracked file inventory (180 files)</summary>

```text
.claude/agents/application-reviewer.md
.claude/agents/posting-fetcher.md
.claude/agents/posting-scorer.md
.claude/commands/add-portal.md
.claude/commands/add-template.md
.claude/commands/apply.md
.claude/commands/expand.md
.claude/commands/gmail-sync.md
.claude/commands/html-report.md
.claude/commands/interview.md
.claude/commands/notion-sync.md
.claude/commands/outcome.md
.claude/commands/rank.md
.claude/commands/reset.md
.claude/commands/setup.md
.claude/settings.json
.claude/skills/job-application-assistant/01-candidate-profile.md
.claude/skills/job-application-assistant/02-behavioral-profile.md
.claude/skills/job-application-assistant/03-writing-style.md
.claude/skills/job-application-assistant/04-job-evaluation.md
.claude/skills/job-application-assistant/05-cv-templates.md
.claude/skills/job-application-assistant/06-cover-letter-templates.md
.claude/skills/job-application-assistant/07-interview-prep.md
.claude/skills/job-application-assistant/08-application-forms.md
.claude/skills/job-application-assistant/09-web-research.md
.claude/skills/job-application-assistant/10-echo-traps.md
.claude/skills/job-application-assistant/SKILL.md
.claude/skills/job-scraper/SKILL.md
.claude/skills/job-scraper/search-queries.md
.claude/skills/upskill/SKILL.md
.cz.toml
.github/FUNDING.yml
.github/ISSUE_TEMPLATE/bug-report.md
.github/ISSUE_TEMPLATE/config.yml
.github/PULL_REQUEST_TEMPLATE.md
.github/upstream-wontport.txt
.github/workflows/ci.yml
.github/workflows/pr-title.yml
.github/workflows/release.yml
.github/workflows/upstream-watch.yml
.gitignore
AGENTS.md
CHANGELOG.md
CLAUDE.md
CONTRIBUTING.md
LICENSE
README.md
SECURITY.md
SETUP.md
assets/mascot/pip_flight_loop.gif
assets/readme/apply.svg
assets/readme/hero.svg
assets/readme/letters.svg
assets/readme/route.svg
company_research/.gitkeep
cover_letters/OpenFonts/fonts/lato/Lato-Bla.ttf
cover_letters/OpenFonts/fonts/lato/Lato-BlaIta.ttf
cover_letters/OpenFonts/fonts/lato/Lato-Bol.ttf
cover_letters/OpenFonts/fonts/lato/Lato-BolIta.ttf
cover_letters/OpenFonts/fonts/lato/Lato-Hai.ttf
cover_letters/OpenFonts/fonts/lato/Lato-HaiIta.ttf
cover_letters/OpenFonts/fonts/lato/Lato-Lig.ttf
cover_letters/OpenFonts/fonts/lato/Lato-LigIta.ttf
cover_letters/OpenFonts/fonts/lato/Lato-Reg.ttf
cover_letters/OpenFonts/fonts/lato/Lato-RegIta.ttf
cover_letters/OpenFonts/fonts/raleway/Raleway-Bold.otf
cover_letters/OpenFonts/fonts/raleway/Raleway-ExtraBold.otf
cover_letters/OpenFonts/fonts/raleway/Raleway-ExtraLight.otf
cover_letters/OpenFonts/fonts/raleway/Raleway-Heavy.otf
cover_letters/OpenFonts/fonts/raleway/Raleway-Light.otf
cover_letters/OpenFonts/fonts/raleway/Raleway-Medium.otf
cover_letters/OpenFonts/fonts/raleway/Raleway-Regular.otf
cover_letters/OpenFonts/fonts/raleway/Raleway-SemiBold.otf
cover_letters/OpenFonts/fonts/raleway/Raleway-Thin.otf
cover_letters/cover.cls
cover_letters/cover_example.tex
cv/main_example.tex
documents/README.md
documents/applications/.gitkeep
documents/cv/.gitkeep
documents/diplomas/.gitkeep
documents/linkedin/.gitkeep
documents/postings/.gitkeep
documents/projects/.gitkeep
documents/references/.gitkeep
job_scraper/.gitkeep
salary_lookup.py
templates/README.md
tests/__init__.py
tests/_bash.py
tests/_upstream.py
tests/test_add_portal_command.py
tests/test_add_template_build_dir.py
tests/test_apply_host_check.py
tests/test_apply_page_count.py
tests/test_apply_records_application.py
tests/test_bash.py
tests/test_changelog_structure.py
tests/test_check_framework_version.py
tests/test_check_upstream_updates.py
tests/test_company_research_cache.py
tests/test_convert_salary_excel.py
tests/test_convert_salary_excel_integration.py
tests/test_expand_command.py
tests/test_fetch_page.py
tests/test_gmail_sync_command.py
tests/test_html_report_command.py
tests/test_install_portal_clis.py
tests/test_install_portal_hooks.py
tests/test_job_key.py
tests/test_latex_guidance.py
tests/test_lint_skills.py
tests/test_notion_sync_command.py
tests/test_onboarding_privacy.py
tests/test_outcome_followup.py
tests/test_outcome_stale.py
tests/test_page_decode.py
tests/test_placeholder_integrity.py
tests/test_posting_gate_wiring.py
tests/test_posting_guard.py
tests/test_python_command_specs.py
tests/test_rank_command.py
tests/test_rank_rounding_cli.py
tests/test_rank_state.py
tests/test_readme_assets.py
tests/test_release_workflow.py
tests/test_reset_command.py
tests/test_reset_documents.py
tests/test_robots_check.py
tests/test_salary_baseline_cli.py
tests/test_salary_chartsheet_cli.py
tests/test_salary_combined_city_cli.py
tests/test_salary_company_header_cli.py
tests/test_salary_count_only_cli.py
tests/test_salary_empty_company_cli.py
tests/test_salary_grouping_cli.py
tests/test_salary_lookup.py
tests/test_salary_metadata_cli.py
tests/test_salary_nonfinite_cli.py
tests/test_salary_notes_sheet_cli.py
tests/test_salary_unicode_cli.py
tests/test_salary_wrapped_header_cli.py
tests/test_scrape_contract.py
tests/test_scrape_provenance.py
tests/test_scrape_seen_jobs_path.py
tests/test_scrape_state.py
tests/test_security_guards.py
tests/test_setup_command.py
tests/test_setup_tinytex.py
tests/test_tools_utf8_output.py
tests/test_tracker_notes_csv_safe.py
tests/test_tracker_status_vocab.py
tests/test_untrusted_input_rules.py
tests/test_upskill_skill.py
tests/test_upstream_checkout.py
tests/test_upstream_crossrefs.py
tests/test_upstream_triage.py
tests/test_verify_layout.py
tests/test_verify_pdf.py
tests/test_workflow_hardening.py
tools/README_SALARY_TOOL.md
tools/check_framework_version.py
tools/check_upstream_updates.py
tools/convert_salary_excel.py
tools/fetch_page.py
tools/html_report.py
tools/install_portal_clis.py
tools/job_key.py
tools/lint_skills.py
tools/page_decode.py
tools/posting_guard.py
tools/rank_state.py
tools/report_data.py
tools/robots_check.py
tools/scrape_state.py
tools/security_guards.py
tools/upstream_triage.py
tools/verify_layout.py
tools/verify_pdf.py
upskill/.gitkeep
```

</details>

### God's Eye View (`gods-eye-view/`)

A real-time browser-based 3D geospatial and OSINT visualization console powered by CesiumJS, Vue 3, Pinia, local Node provider proxies, WebUSB SDR decoding, voice/chat control, and an MCP server.

- [Project README and quick start](gods-eye-view/README.md)
- [Application architecture](gods-eye-view/docs/APPLICATION.md)
- [Renderer contract](gods-eye-view/docs/RENDERER-CONTRACT.md)
- [Code boundaries](gods-eye-view/docs/CODE-BOUNDARIES.md)
- [Tools and MCP server](gods-eye-view/docs/TOOLS.md) · [MCP setup](gods-eye-view/docs/MCP_SETUP.md)
- [Data sources](gods-eye-view/DATA_SOURCES.md)
- [Upstream repository](https://github.com/bilawalsidhu/gods-eye-view)

## What Belongs Here

- Tool setup steps and troubleshooting notes.
- Reusable commands that you run across projects.
- Prompts that produce consistently useful codebase summaries.
- Execution workflows that help finish important work.
- Comparison notes between similar tools.
- Examples of generated outputs that are worth preserving.
- Decisions about when to use a tool and when to avoid it.

## Suggested Workflow

1. Add one note per tool in `docs/<category>/`.
2. Keep reusable prompts in `prompts/`.
3. Store repeatable formats in `templates/`.
4. Add project-specific examples only when they teach a reusable pattern.
5. Review notes after each real project use and update what actually worked.
6. Choose the appropriate category for new docs:
   - `agents/frameworks/` for agent orchestration & execution
   - `agents/memory/` for memory engines & knowledge graphs
   - `agents/skills/` for skill systems & registries
   - `agents/capabilities/` for agent tools & functions
   - `llm-inference/` for LLM optimization
   - `testing/` for test frameworks
   - `ui-components/` for frontend libraries
   - `devops-infra/` for CI/CD and infrastructure
   - `dev-stacks/` for full-stack setups
   - `analysis-docs/` for codebase analysis tools
   - `media/` for video editing, voice cloning, and TTS tools
   - `mobile/` for Android utilities, web-app wrappers, and on-device mobile tools
   - `resources/` for catalogs and meta-tools

## Naming Convention

Use short lowercase filenames with hyphens:

```text
docs/agents/frameworks/crewai-llm-hooks.md
docs/agents/memory/gbrain.md
docs/llm-inference/kv-caching.md
docs/testing/playwright.md
prompts/repo-review.md
templates/tool-note.md
```
