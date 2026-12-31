---
id: module-sgc-nova-architecture
cluster: novus-os
category: modules-modules-sgc-nova
order: 30
status: transitional
version: 1.1.1
title: SGC N.O.V.A Assistant — Architecture
description: Control-plane Go ownership, agent execution path, data boundaries, and
  runtime notes for module sgc-nova.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/sgc-nova/docs/architecture.md
managed_by: sync_private_docs
---
# SGC N.O.V.A Assistant — Architecture

> **Status:** Transitional (Active Go HTTPS proxy · legacy PHP shims broken) · **Runtime Mode:** `plugin` · **Contract:** `panel-agent-api@1.0.0`

## Ownership Boundary

- **Control-plane (`panel-core`):** `internal/domains/runtime/delivery/http/phase13_handlers.go` (2 routes: `POST /api/v1/ai/nova/chat`, `POST /api/v1/ai/nova/gateway/chat`)
- **Legacy PHP plugin manifest (`modules/sgc-nova/module.json`):** declares provider `Novus\Modules\SgcNova\Providers\SgcNovaServiceProvider` and `compatibility.php: >=8.5` as historical plugin metadata; live runtime executes strictly in Go (`novus-panel` / `novus-id`).
- **UI slot:** Widget (`id: sgc-nova-assistant`, `icon: sparkles`)
- **Dependencies:** `novus-id` (>=1.0.0)

## Runtime Design Notes

- Both `POST /api/v1/ai/nova/chat` and `POST /api/v1/ai/nova/gateway/chat` delegate to `handleNovaChat` in `phase13_handlers.go`.
- Enforces SSRF validation and fails closed with HTTP `503 nova_not_configured` when `ai.nova_endpoint` or `ai.nova_api_key` is unset.
- No streaming/SSE support and no dedicated `internal/domains/nova` Go package exist yet.
- In `modules/modules/sgc-nova/src/Backend/Modules/Nova/`, three PHP files (`AssistantController.php`, `AzureAssistantService.php`, `NovaRuntimeSecretsService.php`) contain **broken self-require statements** (`require_once` pointing to their own path), and `NovaWidget.vue` is duplicated across `Copilot/` and `Nova/`.

## Environment Variables Affecting This Module

- `GEMINI_API_KEY`
- `GEMINI_MODEL`
- `OPENAI_API_KEY`
- `OPENAI_BASE_URL`
- `OPENAI_MODEL`

## Source Tree Footprint (`modules/sgc-nova/`)

| Layer | File Count | Status |
| --- | ---: | --- |
| `src/Backend/` | 16 | Legacy PHP reference implementation |
| `src/Frontend/` | 2 | Vue / JS / CSS sources |
| `src/Agent/` | 0 | Host agent logic lives in `SGC-NOVUS/agent-core` |
| `database/` | 0 | PostgreSQL 18 migrations (authoritative set in `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Automated test files in this module repo |

## Known Caveats

- Transitional state: 3 broken self-require PHP shims in `src/Backend/Modules/Nova/`, duplicated `NovaWidget.vue` (`Copilot/` vs `Nova/`).
- Version drift: `module.json` (`1.1.1`), `registry/index.json` (`1.0.0`), `modules/CHANGELOG.md` (`1.0.0`), and `releases/sgc-nova/1.1.1/` (signed `.sig.json` present; orphan `1.0.1/` removed).
- Permissions use colon syntax (`ai:chat:invoke`, `docs:catalog:read`).
