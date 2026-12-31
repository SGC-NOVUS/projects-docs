---
id: module-service-desk-technical-spec
cluster: novus-os
category: modules-modules-service-desk
order: 50
status: stub
version: 1.0.0
title: Service Desk (User Support & Tickets) — Technical Specification
description: Verified manifest contract, Go domain ownership, full file inventory,
  OpenAPI 3.1 endpoint map, and release signature status for module service-desk.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/service-desk/docs/technical-spec.md
managed_by: sync_private_docs
---
# Service Desk (User Support & Tickets) — Technical Specification

## 1. Manifest & Registry Parity

| Field | Value |
| --- | --- |
| **ID / Slug** | `service-desk` |
| **Version (`module.json` on disk)** | `1.0.0` |
| **Version (`registry/index.json`)** | `1.0.0` |
| **Category / Core** | `operations` / `is_core=false` |
| **Runtime Mode** | `plugin` |
| **Platform Contract** | `panel-agent-api@1.0.0` |
| **Provider Class (legacy manifest)** | `Novus\Modules\ServiceDesk\ServiceProvider` |
| **Compatibility (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(legacy PHP field — live runtime is Go `1.27`)* |
| **Installable on Setup** | `false`  |
| **UI Slot** | Sidebar (`route: /support`, `icon: life-buoy`, `order: 17`, `label: sidebar.service_desk`) *(registry stale: `order: 1`)* |
| **Dependencies** | `novus-id` (>=1.0.0) |
| **Release Artifacts (`releases/service-desk/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Go Control-Plane Ownership (`panel-core`)

- **Status:** Stub (no UI, no routes)
- **Go domain(s):** None — only archival hook `POST /api/ims/service-desk/archive` exists inside `internal/domains/ims`
- **OpenAPI 3.1 slice:** [openapi.yaml](openapi.yaml) — **0 paths**, **0 operations**

## 3. Declared Permissions

- `platform.tickets.read`
- `platform.tickets.manage`

## 4. Verified Source File Inventory

### `src/Backend/` (1 files)

- `Services/IncidentService.php`

### `src/Frontend/` (0 files)

*(none)*

### `database/` (1 files)

- `migrations/0001_novus_control_plane_pg18.sql`

### `tests/` (0 files)

*(none)*

### `src/Agent/` (0 files)

*(none)*

## 5. Active OpenAPI 3.1 Endpoint Matrix

No active Go HTTP routes exist for this module in `panel-core` `0.12.1-dev` (`docs/openapi.yaml` has `paths: {}`).

## 6. Validation & Packaging Notes

- Run `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` from the `modules` repository root.
- Release archives require `.tar.gz`, `.sha256`, and RSA-SHA256 `.sig.json` signed with key ID `sgc-novus-modules` before running strict signature verification (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Known caveats for this module:

- Stub module: 0 frontend files, 0 controllers, 0 declared routes, 0 dedicated OpenAPI paths (`paths: {}`).
- `registry/index.json` `slots.sidebar.order` is stale (`1` vs `17` on disk).
