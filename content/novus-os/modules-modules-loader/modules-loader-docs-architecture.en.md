---
id: module-loader-architecture
cluster: novus-os
category: modules-modules-loader
order: 30
status: deferred-v1.1
version: 1.0.0
title: Loader Studio — Architecture
description: Control-plane Go ownership, agent execution path, data boundaries, and
  runtime notes for module loader.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/loader/docs/architecture.md
managed_by: sync_private_docs
---
# Loader Studio — Architecture

> **Status:** Deferred v1.1 (fail-closed in Go) · **Runtime Mode:** `plugin` · **Contract:** `panel-agent-api@1.0.0`

## Ownership Boundary

- **Control-plane (`panel-core`):** None — intentionally absent in `panel-core` Go runtime
- **Legacy PHP plugin manifest (`modules/loader/module.json`):** declares provider `Novus\Modules\Loader\ServiceProvider` and `compatibility.php: >=8.5` as historical plugin metadata; live runtime executes strictly in Go (`novus-panel` / `novus-id`).
- **UI slot:** Sidebar (`route: /loader`, `icon: download-cloud`, `order: 5`, `label: sidebar.loader`)
- **Dependencies:** None

## Runtime Design Notes

- `panel-core/core-go/cmd/audit-go-openapi` explicitly blocks `/api/loader/` and `/api/agent/loader/transcode/report` as deferred v1.1.
- `runtime/delivery/http/handlers_test.go` asserts all 11 `/api/loader/*` routes are absent.
- `AppShell.vue` omits Loader Studio (`/network/loader-studio`) from active sidebar navigation.
- Legacy PHP routes (`src/Backend/Routes/api_loader.php`) outline 11 planned endpoints for projects, transcode, shortlinks/DNS, and SFTP grants.

## Environment Variables Affecting This Module

- No module-specific required environment variables.

## Source Tree Footprint (`modules/loader/`)

| Layer | File Count | Status |
| --- | ---: | --- |
| `src/Backend/` | 6 | Legacy PHP reference implementation |
| `src/Frontend/` | 3 | Vue / JS / CSS sources |
| `src/Agent/` | 0 | Host agent logic lives in `SGC-NOVUS/agent-core` |
| `database/` | 0 | PostgreSQL 18 migrations (authoritative set in `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Automated test files in this module repo |

## Known Caveats

- Deferred v1.1 — zero active Go routes and zero OpenAPI 3.1 paths (`paths: {}`).
- Legacy PHP files in `src/Backend/` are non-executable reference artifacts.
