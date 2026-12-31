---
id: module-settings-architecture
cluster: novus-os
category: modules-modules-settings
order: 30
status: active
version: 1.1.0
title: Platform Settings, Branding, Nomenclature & Integrations — Architecture
description: Control-plane Go ownership, agent execution path, data boundaries, and
  runtime notes for module settings.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/settings/docs/architecture.md
managed_by: sync_private_docs
---
# Platform Settings, Branding, Nomenclature & Integrations — Architecture

> **Status:** Active (Go control-plane · `matrices` deferred v1.1) · **Runtime Mode:** `plugin` · **Contract:** `panel-agent-api@1.0.0`

## Ownership Boundary

- **Control-plane (`panel-core`):** `internal/domains/settings` (7 routes) + `branding` (7 routes) + `nomenclature` (11 routes) + `runtime` (`/api/integrations/*`, `/api/ref-options`, `/api/webhooks*`)
- **Legacy PHP plugin manifest (`modules/settings/module.json`):** declares provider `Novus\Modules\Settings\ServiceProvider` and `compatibility.php: >=8.5` as historical plugin metadata; live runtime executes strictly in Go (`novus-panel` / `novus-id`).
- **UI slot:** Sidebar (`route: /settings`, `icon: settings`, `order: 12`, `label: sidebar.settings`)
- **Dependencies:** None

## Runtime Design Notes

- `panel_settings` supports dynamic categories including **`sso_external`** (hot-reloaded without restarting `novus-panel`) and **`enforce_panel_login`**.
- Nomenclature (migrations `0015`–`0018`) separates immutable internal **UUIDv7** IDs from monotonic human-readable IDs (`novus_id.nomenclature_sequences` + `nomenclature_counters`) serialized with `SELECT ... FOR UPDATE`. Decreasing a counter below the high-water mark returns `409 counter_value_would_repeat_id`.
- `novus-installer` `v0.2.4-dev+` always reserves `NID-0000000` for the initial `global_admin` account.
- Theme compatibility: `resources/css/themes.css` aliases `neon_blue`/`midnight` alongside `neon-blue`/`nebula` so Go `branding`, `themeCatalog.js`, and migration `0003` render identically in dark and light modes.
- Default Nginx limit for `/api/branding/upload` is `3 MiB`.

## Environment Variables Affecting This Module

- `CLOUDFLARE_API_TOKEN`
- `TELEGRAM_BOT_TOKEN`
- `GEMINI_API_KEY`
- `OPENAI_API_KEY`
- `NOVUS_PANEL_ENV_FILE`

## Source Tree Footprint (`modules/settings/`)

| Layer | File Count | Status |
| --- | ---: | --- |
| `src/Backend/` | 12 | Legacy PHP reference implementation |
| `src/Frontend/` | 16 | Vue / JS / CSS sources |
| `src/Agent/` | 0 | Host agent logic lives in `SGC-NOVUS/agent-core` |
| `database/` | 5 | PostgreSQL 18 migrations (authoritative set in `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Automated test files in this module repo |

## Known Caveats

- Release archive `releases/settings/1.1.0/` is missing `.sig.json`; `registry/index.json` still lists `1.0.0`.
- `/api/matrices*` routes from legacy `api_settings.php` are deferred v1.1 (`0` OpenAPI paths).
