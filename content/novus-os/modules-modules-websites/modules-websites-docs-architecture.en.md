---
id: module-websites-architecture
cluster: novus-os
category: modules-modules-websites
order: 30
status: active
version: 1.2.0
title: Websites, Nginx Virtual Hosts, PHP-FPM & SSL — Architecture
description: Control-plane Go ownership, agent execution path, data boundaries, and
  runtime notes for module websites.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/websites/docs/architecture.md
managed_by: sync_private_docs
---
# Websites, Nginx Virtual Hosts, PHP-FPM & SSL — Architecture

> **Status:** Active (Go control-plane) · **Runtime Mode:** `plugin` · **Contract:** `panel-agent-api@1.0.0`

## Ownership Boundary

- **Control-plane (`panel-core`):** `internal/domains/runtime` (99 `/api/websites/*` + 10 `/api/sites/*` = 109 OpenAPI paths)
- **Legacy PHP plugin manifest (`modules/websites/module.json`):** declares provider `Novus\Modules\Websites\ServiceProvider` and `compatibility.php: >=8.5` as historical plugin metadata; live runtime executes strictly in Go (`novus-panel` / `novus-id`).
- **UI slot:** Sidebar (`route: /websites`, `icon: globe`, `order: 4`, `label: sidebar.websites`)
- **Dependencies:** `files` (>=1.0.0)

## Runtime Design Notes

- Executes host-side changes through signed `novus-agent` `ExecuteWebsiteIntent` RPCs (`vhost.*`, `ssl.*`, `php.*`, `supervisor.*`, `cloudflare.*`).
- `agent-core` `v0.8.1-dev` runs **`conflicts.go`** before every Nginx apply/reload, rejecting duplicate `server_name`, duplicate `default_server`, and colliding `limit_req_zone` directives.
- ACME certificates auto-renew every 12 hours via `agent-core/pkg/acme`.
- Classic PHP defaults are controllable via `NOVUS_WEBSITE_PHP_*` and `NOVUS_PHP_INI_*` env vars on `novus-panel`.

## Environment Variables Affecting This Module

- `CLOUDFLARE_API_TOKEN`
- `NOVUS_WEBSITE_PHP_VERSION`
- `NOVUS_WEBSITE_PHP_EXTENSIONS`
- `NOVUS_PHP_INI_MEMORY_LIMIT`
- `NOVUS_PHP_INI_UPLOAD_MAX_FILESIZE`
- `NOVUS_PHP_INI_MAX_EXECUTION_TIME`

## Source Tree Footprint (`modules/websites/`)

| Layer | File Count | Status |
| --- | ---: | --- |
| `src/Backend/` | 14 | Legacy PHP reference implementation |
| `src/Frontend/` | 8 | Vue / JS / CSS sources |
| `src/Agent/` | 0 | Host agent logic lives in `SGC-NOVUS/agent-core` |
| `database/` | 0 | PostgreSQL 18 migrations (authoritative set in `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Automated test files in this module repo |

## Known Caveats

- Version/registry mismatch: `module.json` (`1.2.0`), `registry/index.json` (`1.0.0`, stale `install_requirements: ["nginx", "certbot", "php-fpm"]` vs `["nginx", "php-fpm"]` on disk), `modules/CHANGELOG.md` (`1.4.0`).
- `releases/websites/1.2.0/` exists; verify signature status before strict signed installs.
