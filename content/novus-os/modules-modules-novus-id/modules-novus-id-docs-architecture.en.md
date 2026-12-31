---
id: module-novus-id-architecture
cluster: novus-os
category: modules-modules-novus-id
order: 30
status: active-standalone
version: 1.1.0
title: NOVUS•ID SSO & OIDC Provider — Architecture
description: Control-plane Go ownership, agent execution path, data boundaries, and
  runtime notes for module novus-id.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/novus-id/docs/architecture.md
managed_by: sync_private_docs
---
# NOVUS•ID SSO & OIDC Provider — Architecture

> **Status:** Active (standalone Go binary `novus-id` + `novusidadmin`) · **Runtime Mode:** `plugin` · **Contract:** `panel-agent-api@1.0.0`

## Ownership Boundary

- **Control-plane (`panel-core`):** `internal/domains/novusid` (24 Go files, 80 mux routes in standalone `cmd/novus-id`) + `internal/domains/novusidadmin` (10 Go files, 25 mux routes in `novus-panel`)
- **Legacy PHP plugin manifest (`modules/novus-id/module.json`):** declares provider `Novus\Modules\NovusId\ServiceProvider` and `compatibility.php: >=8.5` as historical plugin metadata; live runtime executes strictly in Go (`novus-panel` / `novus-id`).
- **UI slot:** Sidebar (`route: /sso`, `icon: key-round`, `order: 13`, `label: sidebar.novus_id`)
- **Dependencies:** None

## Runtime Design Notes

- Runs as an isolated Go binary (`novus-id.service`, user `novus_id`) bound strictly to loopback (`127.0.0.1:18086`) behind Nginx (`https://id.domain.com`). Nginx returns `404` on external `/health`.
- Signs OIDC tokens with RSA-2048 PKCS#8 key `/etc/novus/id-go/active.pem` (`0600 novus_id:novus_id`); supports zero-downtime rotation via `NOVUS_ID_RETIRED_JWKS_FILE` / `NOVUS_ID_RETIRED_PUBLIC_KEYS`.
- Database role `novus_id` is **SELECT-only** on `oauth_clients`; self-service OAuth2 app CRUD (migration `0082`) executes via four `SECURITY DEFINER` PostgreSQL functions enforcing `owner_user_id`, `is_trusted = false`, and quota **10** (`oauth_app_limit_reached`).
- `novus-panel` exposes `/api/novusid/admin/*` (19 routes, incl. one-click NOVUS•ID TLS/Nginx provisioning `2674232`) and `/api/sso/*` (6 routes) via `internal/domains/novusidadmin`.
- Only module with an automated smoke test (`tests/frontend-smoke.mjs`, Playwright).

## Environment Variables Affecting This Module

- `NOVUS_ID_HTTP_ADDR` (`127.0.0.1:18086` loopback mandatory)
- `NOVUS_ID_POSTGRES_DSN` (`novus_id`)
- `NOVUS_ID_ISSUER`
- `NOVUS_ID_SIGNER_FILE`
- `NOVUS_ID_PASSKEY_ORIGIN`
- `NOVUS_ID_REGISTRATION_ENABLED`
- `NOVUS_ID_RETIRED_JWKS_FILE`
- `NOVUS_ID_RETIRED_PUBLIC_KEYS`

## Source Tree Footprint (`modules/novus-id/`)

| Layer | File Count | Status |
| --- | ---: | --- |
| `src/Backend/` | 37 | Legacy PHP reference implementation |
| `src/Frontend/` | 13 | Vue / JS / CSS sources |
| `src/Agent/` | 0 | Host agent logic lives in `SGC-NOVUS/agent-core` |
| `database/` | 2 | PostgreSQL 18 migrations (authoritative set in `panel-core/database/migrations_pg/`) |
| `tests/` | 1 | Automated test files in this module repo |

## Known Caveats

- Release archive `releases/novus-id/1.1.0/` is missing `.sig.json`; `registry/index.json` still lists `1.0.0`.
- Nested legacy manifest `src/Backend/Modules/NovusId/module.json` still declares `version: 0.1.0` (`beta`).
- Duplicate Vue components exist between `src/Backend/Modules/NovusId/Resources/js/` and `src/Frontend/NovusId/`.
- Permission names in `module.json` use colon syntax (`auth:login`, `auth:users:read`, `auth:sessions:write`) instead of `platform.*`.
