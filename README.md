# SAK LLM API's

**Unified Multi-Provider LLM Router & Gateway**

**Author:** Tamil Selvam M — B.Sc. Computer Science (AI & ML), Takshashila University

---

## Overview

**SAK LLM API's** is a self-hosted, multi-provider LLM router and API gateway designed to unify heterogeneous AI model endpoints behind a single, standards-compatible local server. Instead of wiring separate SDKs, credentials, rate-limit handlers, and wire formats for each upstream provider, clients authenticate once against the gateway (`sak-...` unified API key) and route requests dynamically across configured provider pools with automatic failover, quota metering, and optional prompt compression.

### Key Engineering Capabilities

- **Multi-Protocol Gateway Surface:** Exposes OpenAI-compatible (`/v1/chat/completions`, `/v1/responses`, `/v1/embeddings`, `/v1/images/generations`, `/v1/audio/*`, `/v1/models`), Anthropic Messages (`/v1/messages`), native Gemini (`generateContent`), Ollama-compatible (`/api/tags`, `/api/chat`, `/api/show`), Web Search, Decision Extraction (`/v1/decisions`), and an MCP server (`/mcp`).
- **Adaptive Routing & Failover:** Evaluates models via configurable routing strategies (`priority`, `balanced`, `smartest`, `fastest`, `reliable`, `custom`, and decision-based routing) with named fallback chains (`auto:<chain>`), multi-model fusion (`fusion`), per-key cooldowns, and cross-model context handoff.
- **Security & Credential Isolation:** Upstream provider keys are encrypted at rest using AES-256-GCM in SQLite (`better-sqlite3` / `node:sqlite`), while error sanitization and console log redaction scrub `sak-...` and upstream secrets before emission.
- **Prompt Compression & Response Caching:** Includes a configurable compression pipeline (`server/src/services/compression/`) with fidelity gating and an in-memory/SQLite response cache.
- **Operator Surfaces:**
  - **Web Dashboard (`client/`):** React + Vite + Tailwind UI for model routing, API key management, playground testing, analytics, and logs.
  - **CLI (`cli/`):** `sak-llm-apis` CLI for configuring coding agents (Claude Code, Codex CLI, Cline, Continue, Aider, OpenCode, Goose, Roo Code, etc.) and managing keys.
  - **Desktop App (`desktop/`):** Electron tray/menu-bar application (`com.sak.llmapis.desktop`) bundling the local server and dashboard.

---

## Monorepo Architecture

| Workspace | Package | Role |
| --------- | ------- | ---- |
| `shared/` | `@sak-llm-apis/shared` | Shared TypeScript types across server and client |
| `server/` | `@sak-llm-apis/server` | Express API gateway, SQLite persistence, provider adapters, router, MCP server |
| `client/` | `@sak-llm-apis/client` | React 19 + Vite dashboard (60 localized UI dictionaries) |
| `cli/` | `sak-llm-apis` | Coding-agent setup generators, `doctor` diagnostics, and key management CLI |
| `desktop/` | `sak-llm-apis-desktop` | Electron desktop wrapper with system tray popover and embedded server host |

---

## Quick Start

### Prerequisites

- **Node.js:** `>=20.18.0 <25.0.0`
- **npm:** `>=10.0.0`

### 1. Install Dependencies

```bash
npm install
```

### 2. Development Mode

Starts both the backend gateway (`server/`) and the Vite frontend (`client/`):

```bash
npm run dev
```

### 3. Production Build

Compiles `server/`, `cli/`, and `client/`:

```bash
npm run build
```

### 4. Docker Deployment

```bash
docker compose up -d --build
```

The `sak-llm-apis` service binds to `127.0.0.1:3001` by default and persists SQLite data in the `sak-llm-apis-data` volume.

---

## Coding Agent CLI (`sak-llm-apis`)

Configure any supported coding agent to route through your local gateway:

```bash
# Inspect supported agents
npx sak-llm-apis list

# Configure an agent (e.g., Claude Code or Codex CLI)
npx sak-llm-apis setup-claude --url http://127.0.0.1:3001
npx sak-llm-apis setup-codex --url http://127.0.0.1:3001

# Verify routing diagnostics
npx sak-llm-apis doctor
```

Environment variables recognized by the CLI:

- `SAK_LLM_APIS_URL` — Gateway base URL (default: `http://localhost:3001`)
- `SAK_LLM_API_KEY` — Unified gateway API key (`sak-...`)
- `SAK_LLM_APIS_DASHBOARD_TOKEN` — Dashboard session token for `sak-llm-apis keys ...`

---

## API Documentation

When the server is running, interactive OpenAPI documentation and the JSON schema are served directly from the local instance:

- **API Reference UI:** `GET /v1/docs`
- **OpenAPI 3.0 Spec:** `GET /v1/openapi.json`

---

## Verification & Scripts

| Command | Description |
| ------- | ----------- |
| `npm run build` | Build `server`, `cli`, and `client` workspaces |
| `npm run lint` | Run ESLint across `server` and `cli` |
| `npm test` | Run bootstrap checks and workspace test suites |
| `npm run test:migrations` | Run SQLite migration round-trip tests |

---

## License

MIT License — Copyright (c) 2026 Tamil Selvam M. See [LICENSE](./LICENSE) for details.
