---
id: module-users-architecture
cluster: novus-os
category: modules-modules-users
order: 30
status: active
version: 1.0.0
title: User Directory & Account Lifecycle — Architecture
description: Control-plane Go ownership, agent execution path, data boundaries, and
  runtime notes for module users.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/users/docs/architecture.md
managed_by: sync_private_docs
---
# User Directory & Account Lifecycle — Architecture

> **Status:** Active (Go control-plane) · **Runtime Mode:** `plugin` · **Contract:** `panel-agent-api@1.0.0`

## Ownership Boundary

- **Control-plane (`panel-core`):** `internal/domains/users` (20 mux routes)
- **Legacy PHP plugin manifest (`modules/users/module.json`):** declares provider `Novus\Modules\Users\ServiceProvider` and `compatibility.php: >=8.5` as historical plugin metadata; live runtime executes strictly in Go (`novus-panel` / `novus-id`).
- **UI slot:** Sidebar (`route: /users`, `icon: users`, `order: 10`, `label: sidebar.users`)
- **Dependencies:** None

## Runtime Design Notes

- Internal primary keys use **UUIDv7** (`nid_id`), while external user IDs use monotonic **`NID-`** nomenclature (`NID-0000000` reserved for initial `global_admin`).
- Authoritative tables live in PostgreSQL 18 `novus_id` (migrations `0001`, `0003`, `0014`).
- Remember the **7 seeded roles**: `viewer`, `operator`, `server_admin`, `db_manager`, `admin`, `global_admin`, `system_admin` (no `reseller`, `manager`, `support`, or `client` system roles).
- Accounts holding `system_admin` strictly require a pre-enrolled WebAuthn Passkey (`identity_mfa_unavailable` otherwise).

## Environment Variables Affecting This Module

- No module-specific required environment variables.

## Source Tree Footprint (`modules/users/`)

| Layer | File Count | Status |
| --- | ---: | --- |
| `src/Backend/` | 4 | Legacy PHP reference implementation |
| `src/Frontend/` | 7 | Vue / JS / CSS sources |
| `src/Agent/` | 0 | Host agent logic lives in `SGC-NOVUS/agent-core` |
| `database/` | 1 | PostgreSQL 18 migrations (authoritative set in `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Automated test files in this module repo |

## Known Caveats

- Legacy PHP files in `src/Backend/` are superseded by `core-go/internal/domains/users`.
