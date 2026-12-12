# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repo Is

Agentic OS is a **spec-first** repository whose implementation has started. Alongside architecture specifications, research data, and operational ledgers, the repo now contains runnable code: a root `package.json` + `tsconfig.json` (TypeScript), `apps/zo-super-server/` (Python MCP server), `services/loop-harness/`, `agents/` (durable LangGraph agents under `agents/{trend_arbitrage,social_content,microsaas_factory}` + `agents/shared/`), `skills/task-manager/`, `src/metropolis/` (car-kernel, TypeScript), `docker/`, and `holaos/`.

The **current proof slice** is the CAR Kernel (`src/metropolis/car-kernel/`) plus the TASK-MANAGER skill (`skills/task-manager/`) — these are implemented and runnable. **Phase 0** (the voice-to-action pipeline described in `spec-pack/phase-0-build-plan.md`) is the next build target; its voice bridge, command router, and approval-gate directories (`services/spokenly-mcp-bridge/`, `apps/voice-orion/`, `services/approval-gate/`) do not yet exist.

**Available commands** (see `package.json`):
- `npm run typecheck` — TypeScript type check (no emit)
- `npm run build:car` — compile `src/metropolis/` via `tsc`
- `npm run example:car` — compile and run the car-kernel example
- `bun run build:task-manager` — build `skills/task-manager/`

Python agents run under `docker/docker-compose.yml` with `restart: on-failure`. `spec-pack/repo-layout.md` defines the target topology (note: `spec-pack/` serves as the docs directory — that file refers to it as `docs/`, but the actual directory is `spec-pack/`).

Agent environment variables are templated in `.env.example` — copy it to `.env` and fill in secrets before running anything locally. Never commit `.env`, `*.pem`, or `*.key` files.

## Canonical Reading Order

Start here to understand the system:

1. `spec-pack/master-spec.md` — the system contract and nine-layer definition
2. `spec-pack/deployment-blueprint.md` — deployment stages and topology diagram
3. `spec-pack/phase-0-build-plan.md` — current build focus (the proof slice)
4. `spec-pack/repo-layout.md` — planned folder topology
5. `spec-pack/holaos-architecture.md` — HolaOS runbook and workspace architecture

Diagrams live in `spec-pack/assets/` as PNG. The intended convention (per `CONTRIBUTING.md`) is to store D2 source files (`.d2`) alongside rendered PNGs, but no `.d2` sources exist yet.

## Nine-Layer Architecture

The system converts spoken intent into verified, auditable action through nine layers:

| Layer | Purpose | Key Component |
|---|---|---|
| Voice edge | Human speech input and clarification | Spokenly MCP |
| Desktop edge | Physical machine control | tmux, VS Code browser, SSH |
| Command edge | Discovery, classification, routing | Voice Orion, Command Palette |
| Execution edge | CLI, API, browser, shortcut actions | DLAM / R1, Zo API |
| Orchestration mesh | Multi-agent coordination | OpenClaw |
| Memory and identity | Canonical truth and history | R.I.P., Knowledge Graph |
| Governance and verification | Approval gates, evidence checks | Aegis, Violet Covenant |
| Productization and packaging | Reusable portable bundles | zopack |
| Ambient state and storytelling | Visible system health UX | glyphy pets, CYOA |

The core data flow: `Voice → Command Router → Policy/Approval Gate → Execution Plane → Evidence Capture → Memory/Identity`

### Component Name to Code Location

Concept names used in the spec differ from planned folder names. Reference this table when implementing:

| Concept Name | Planned Code Location |
|---|---|
| Spokenly MCP (voice clarification) | `services/spokenly-mcp-bridge/` |
| Voice Orion (command parser) | `apps/voice-orion/` |
| Command Palette | `apps/command-palette/` |
| DLAM / R1 (desktop control) | `apps/desktop-control/` |
| Operator Console | `apps/operator-console/` |
| OpenClaw (orchestration) | `integrations/openclaw/` |
| R.I.P. (canonical memory sync) | `services/rip-canon-sync/` |
| Knowledge Graph sync | `services/knowledge-graph-sync/` |
| Aegis / Violet Covenant (policy) | `services/approval-gate/`, `packages/policy/` |
| zopack | `skills/zopack/` |
| glyphy pets | `skills/glyphy-pets/` |
| Voice agent daemon | `skills/voice-agent-daemon/` |

## Governance Principles

These principles govern all design and implementation decisions:

- **No proof, no claim.** Every action must produce evidence.
- **High-risk actions must be approved.** Approval gate is not optional.
- **Prefer reversible decisions.** Keep options open.
- **Canonical memory must be diffable.** R.I.P. stores canonical truth; Knowledge Graph stores operational context.
- **Packaging must be reproducible.** zopack bundles are the portability unit.

## Current Folder Structure

```
agentic-os/
├── .env.example       # Canonical env var template for the agent stack
├── .claude/           # ECC-generated agent config (do not edit manually)
│   ├── ecc-tools.json
│   ├── identity.json  # technical / Python / detailed verbosity
│   ├── skills/agentic-os/SKILL.md   # commit conventions, code style
│   └── homunculus/instincts/inherited/agentic-os-instincts.yaml
├── .agents/           # ECC skill mirror for other agent clients
│   └── skills/agentic-os/SKILL.md
├── .codex/            # OpenAI Codex agent config
├── .devin/            # Devin agent config
├── package.json       # npm scripts: typecheck, build:car, example:car
├── tsconfig.json      # TypeScript compiler config
├── _docs/             # Dependency notes and scratch docs
├── agents/            # Durable LangGraph agents (Python)
│   ├── shared/        # Shared utilities (delta-dict returns, BaseMessage helpers)
│   ├── trend_arbitrage/
│   ├── social_content/
│   └── microsaas_factory/
├── apps/
│   └── zo-super-server/   # FastAPI MCP/SSE gateway (Python)
├── docker/            # Dockerfile.agent, docker-compose.yml (restart: on-failure)
├── holaos/            # Runbooks, memory, skills, workspaces
│   ├── skills/
│   │   └── skill-registry.json   # Third-party skill catalog (v1.0.0)
│   └── workspaces/               # Per-agent workspace configs
├── ops/
│   ├── ledgers/       # Append-only JSON ledgers
│   │   ├── big_bank_database.json              # Canonical research sweep database
│   │   ├── big_bank_database_append_*.json     # Dated append files
│   │   └── storage_migration.json              # Mac Mini → external SSD migration log
│   └── runbooks/
├── research/          # Research sweep outputs and strategic reports
│   ├── *.md           # Markdown sweep and council reports (see naming patterns below)
│   ├── big_bank_database.json      # Optional copy of ops/ledgers/big_bank_database.json (may lag)
│   ├── night-sweeps/               # Night sweep markdown reports
│   ├── big_bank_night_sweeps/      # Night sweep JSON outputs
│   └── big_bank_morning_sweeps/    # Morning sweep JSON outputs
├── services/
│   └── loop-harness/
├── skills/
│   └── task-manager/
├── spec-pack/         # Architecture specs and diagrams (canonical)
│   ├── assets/        # PNG architecture diagrams
│   └── *.md           # master-spec, deployment-blueprint, phase-0-build-plan, repo-layout, holaos-architecture
└── src/
    └── metropolis/    # car-kernel (TypeScript)
```

Always append sweep data to `ops/ledgers/big_bank_database.json` — that is the canonical ledger. **Note:** as of this writing the file has a JSON parse error around line 827; repair the malformed JSON before appending. `research/big_bank_database.json` is an optional manual copy that may lag behind and should not be used as an append target.

## Zo Super Server

`apps/zo-super-server/` is a minimal FastAPI gateway scaffold. MCP JSON-RPC and persistent SSE streaming are not yet implemented.

**Endpoints:**
- `GET /` — health check
- `POST /api/mcp` — authenticated JSON echo; returns `{"received": <body>, "status": "ok"}`. Does not implement MCP JSON-RPC yet. Requires `Authorization: Bearer <token>` or `X-API-Token: <token>`
- `GET /sse` — one-shot Server-Sent Events health ping; emits one keepalive event then closes. Tool output is not currently streamed.

**Environment variables:**
- `ZO_SUPER_SERVER_HOST` — bind host (default `0.0.0.0`)
- `ZO_SUPER_SERVER_PORT` — bind port (default `8000`)
- `ZO_SUPER_SERVER_TOKEN` — shared secret for Bearer/X-API-Token auth (defaults to `changeme` if unset — always set a unique value before exposing the server on a network)

**Run locally:**
```
cd apps/zo-super-server
export ZO_SUPER_SERVER_TOKEN="replace-with-a-unique-token"
uvicorn main:app --host "${ZO_SUPER_SERVER_HOST:-0.0.0.0}" --port "${ZO_SUPER_SERVER_PORT:-8000}"
```

See `apps/zo-super-server/README.md` for the full endpoint reference.

## Agent Environment Variables

`.env.example` is the canonical reference for all environment variables consumed by the agent stack. Copy it to `.env` before running agents locally.

Key variables:

| Variable | Purpose |
|---|---|
| `ANTHROPIC_API_KEY` | LLM inference |
| `CHECKPOINT_BACKEND` | `memory` (local dev) or `dynamodb` (production) |
| `LANGGRAPH_CHECKPOINT_TABLE` | DynamoDB table name when using `dynamodb` backend |
| `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` / `AWS_DEFAULT_REGION` | AWS credentials for DynamoDB checkpointing |
| `MEMORY_ROOT` | Root path for file-backed memory |
| `MUSASHI_API_KEY` | Musashi prediction markets skill |
| `FIRECRAWL_API_KEY` | Firecrawl browser automation skill |
| `FAL_KEY` | Fal.ai image/video generation (planned; not yet wired into agents) |
| `TYPEFULLY_API_KEY` | Social content publishing (planned; social agent currently only logs a scheduling message) |
| `REPLICATE_API_TOKEN` | Replicate model inference (planned; not yet wired into agents) |
| `CLOUDFLARE_*` | Cloudflare R2 / Workers |
| `COINBASE_*` | Coinbase x402 USDC billing (planned; microsaas agent logs deployment but does not bill) |
| `SENTRY_DSN` | Error tracking (planned; Sentry is not yet initialized in agent code) |

**Never commit `.env`, `*.pem`, or `*.key` files.** The `.gitignore` excludes them.

## ECC-Generated Agent Config

The `.claude/`, `.agents/`, and `.codex/` directories were generated by **ECC Tools** (2026-08-27) from an automated analysis of the repo's commit history and code style. **Do not edit these files manually** — they are regenerated by ECC when the repo evolves. (`.devin/skills/task-manager/SKILL.md` predates ECC and is not ECC-managed; it can be edited directly.)

**What they encode** (from `.claude/identity.json` and `.claude/skills/agentic-os/SKILL.md`):

- **Identity:** technical user, Python primary domain, detailed verbosity, code comments on
- **Code style:** PascalCase classes, `SCREAMING_SNAKE_CASE` constants, relative imports within packages, named exports
- **Commit conventions:** conventional commits — `feat:` and `fix:` prefixes (ECC-encoded); `chore:`, `docs:`, `refactor:` are also used by repository policy; average message length ~67 characters

**Instincts** (from `.claude/homunculus/instincts/inherited/agentic-os-instincts.yaml`):
- Conventional commit format (confidence 0.85)
- Commit message length ~67 chars (confidence 0.60)

The `.agents/skills/agentic-os/SKILL.md` file mirrors the Claude-specific skill for Codex. Use the commit conventions encoded here on all new commits to this repo.

## HolaOS Skill Registry

`holaos/skills/skill-registry.json` catalogs third-party skills available to agents in this workspace. Version 1.0.0, sourced from VoltAgent/awesome-agent-skills.

**Featured skills** (3 of 13 registered; see registry for full list):
- `musashi/musashi-api` — prediction markets API
- `coinbase/monetize-service` — USDC x402 micropayment billing
- `firecrawl/firecrawl-build-interact` — browser automation and web scraping

`holaos/workspaces/` contains per-agent workspace configs (tool permissions, memory settings, skill bindings). Read these before wiring a new agent into HolaOS.

## Research Sweep Convention

The repo runs recurring **Big Bank triple-sweep** research tasks on JPMorgan Chase (JPM) and its peers (BAC, WFC, C, GS, MS). Each sweep produces:

- A **Markdown report** in `research/` (see naming patterns below)
- A **JSON entry** appended to `ops/ledgers/big_bank_database.json`

**Markdown naming patterns** — two patterns coexist in `research/`:
- `YYYY-MM-DD-{sweep-type}-sweep.md` — canonical going forward (e.g., `2026-05-10-noon-sweep.md`)
- `big-bank-{sweep-type}-sweep-YYYY-MM-DD.md` — older pattern (e.g., `big-bank-morning-sweep-2026-05-02.md`)

Use `YYYY-MM-DD-{sweep-type}-sweep.md` for new sweeps. Subdirectory outputs go to `research/night-sweeps/`, `research/big_bank_night_sweeps/`, or `research/big_bank_morning_sweeps/` depending on sweep type.

**Reading the full sweep history** requires consulting both `ops/ledgers/big_bank_database.json` AND the dated `ops/ledgers/big_bank_database_append_*.json` files — the canonical file may not contain the most recent entries, which live only in dated append files until they are merged.

**JSON ledger schema** — three record variants coexist:
- Current format: `{ "timestamp", "sweep_type", "results": { "target": {...}, "peers": [...] } }`
- Older format: `{ "timestamp", "sweep_type", "entries": [...] }` or top-level `"target"` / `"peers"` keys
- Report format (some dated append files): top-level `"report_meta"`, `"report_text"`, `"identity"`, and `"stock_movement"` fields

New entries should use the current format. The "Big Bank" alias maps to JPM (JPMorgan Chase & Co., ticker `JPM`, CIK `0000019617`).

**Non-sweep research outputs** also live in `research/`. These use a different naming pattern and are not Big Bank sweeps:
- `YYYY-MM-DD-model-council-*.md` — Model Council reports: multi-model brainstorm/strategy sessions where several AI models each occupy a "council seat" (e.g., `2026-09-06-model-council-viral-ai-ideas.md`). These are strategic ideation outputs, not financial data sweeps, and are not appended to the JSON ledger.

## Planned Implementation Structure

Phase 0 build is underway. Several directories from the target topology in `spec-pack/repo-layout.md` already exist (`apps/`, `services/`, `agents/`, `skills/`, `ops/`). Still to be added:

```
apps/          voice-orion, command-palette, desktop-control, operator-console
services/      spokenly-mcp-bridge, approval-gate, knowledge-graph-sync, rip-canon-sync
integrations/  notion, google, openclaw, zo, macos
packages/      core, policy, memory, routing, telemetry
skills/        voice-agent-daemon, zopenclaw, zopack, glyphy-pets
routes/        api, pages
```

Phase 0 minimum viable remaining targets (per `spec-pack/phase-0-build-plan.md` deliverables): `services/spokenly-mcp-bridge/`, `apps/voice-orion/`, `apps/operator-console/`, and `packages/{core,policy,memory,routing}`.
