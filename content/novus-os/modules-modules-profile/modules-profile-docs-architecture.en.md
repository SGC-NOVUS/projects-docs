---
id: module-profile-architecture
cluster: novus-os
category: modules-modules-profile
order: 30
status: active
version: 1.0.0
title: Operator Profile, Passkeys, API Keys & SSH Keys — Architecture
description: Control-plane Go ownership, agent execution path, data boundaries, and
  runtime notes for module profile.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/profile/docs/architecture.md
managed_by: sync_private_docs
---
# Operator Profile, Passkeys, API Keys & SSH Keys — Architecture

> **Status:** Active (Go control-plane) · **Runtime Mode:** `plugin` · **Contract:** `panel-agent-api@1.0.0`

## Ownership Boundary

- **Control-plane (`panel-core`):** `internal/domains/profile` (6 Go files, 18 mux routes) + `internal/domains/security` (`GET /api/client/account` API key account helper)
- **Legacy PHP plugin manifest (`modules/profile/module.json`):** declares provider `Novus\Modules\Profile\ServiceProvider` and `compatibility.php: >=8.5` as historical plugin metadata; live runtime executes strictly in Go (`novus-panel` / `novus-id`).
- **UI slot:** User menu (`route: /profile`, `icon: user`, `label: user_menu.profile`)
- **Dependencies:** `users` (>=1.0.0)

## Runtime Design Notes

- Owns 14 `/api/profile*` routes and 3 `/api/client/account/ssh-keys*` routes in `internal/domains/profile`.
- API key account summary (`GET /api/client/account`) lives alongside `/api/auth/api-keys*` in `internal/domains/security/delivery/http/api_keys.go`.
- Avatar uploads are stored safely outside web roots and served via `/api/profile/avatar/`.
- Social unlink rejects disconnecting the user's last remaining login method to prevent self-lockout.

## Environment Variables Affecting This Module

- No module-specific required environment variables.

## Source Tree Footprint (`modules/profile/`)

| Layer | File Count | Status |
| --- | ---: | --- |
| `src/Backend/` | 6 | Legacy PHP reference implementation |
| `src/Frontend/` | 8 | Vue / JS / CSS sources |
| `src/Agent/` | 0 | Host agent logic lives in `SGC-NOVUS/agent-core` |
| `database/` | 0 | PostgreSQL 18 migrations (authoritative set in `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Automated test files in this module repo |

## Known Caveats

- `/api/client/account` is mapped to the `security` module OpenAPI slice (owned by `security/delivery/http/api_keys.go`), while SSH key paths under `/api/client/account/ssh-keys*` belong to `profile`.
