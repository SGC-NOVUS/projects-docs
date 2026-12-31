---
id: panel-core-technical-index
cluster: novus-os
category: panel-core-panel-core-technical
order: 1
status: active
version: 0.12.1-dev
title: Technical Architecture & Engineering Guide
description: Engineering overview of the pure Go panel-core backend, standalone novus-id
  IdP, embedded Vue 3.5 SPAs, security posture, and build pipeline.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/technical/README.md
managed_by: sync_private_docs
---
# Technical Architecture & Engineering Guide

*(The previous Russian technical summary is archived at `docs/dev/archive/ru-snapshots/technical_README_ru.md`.)*

## Repository Layout

- `core-go/` — Go `1.27` module (`626` `.go` files, `297` `*_test.go` files)
  - `cmd/novus-panel`, `cmd/novus-id`, `cmd/audit-go-openapi`, `cmd/novus-import-mounts`
  - `internal/domains/` — 24 domain packages
  - `internal/platform/` — config, PostgreSQL (`pgx/v5`), optional MySQL/MariaDB (`go-sql-driver/mysql`), crypto, middleware, logging
  - `proto/` — mirrored Agent gRPC protos
  - `web/` — embedded Panel SPA (`core-go/web/dist`)
- `resources/` — Vue 3.5 / Vite 8 / Tailwind CSS 4.3 frontend (`128` `.vue` files, `173` `.ts`/`.js`/`.mjs` files), `locales/{en,ru,uk}/` (`5,249` keys), `emails/` (`vue-email` compiler)
- `database/migrations_pg/` — 83 active PostgreSQL 18 migrations (`0001`–`0082`)
- `deploy/` — systemd units, Nginx templates, `migrate-postgres.sh`, `release/build_go_release.sh`
- `docs/` — English SSOT documentation (this directory)

## Key Engineering Dependencies (`core-go/go.mod`)

`pgx/v5 v5.13.0`, `go-sql-driver/mysql v1.11.0`, `google.golang.org/grpc v1.85.0`, `protobuf v1.36.12`, `coder/websocket v1.8.15`, `coreos/go-oidc/v3 v3.22.0`, `go-webauthn/webauthn v0.18.2`, `golang-jwt/jwt/v5 v5.4.0`, `robfig/cron/v3 v3.0.1`, `golang.org/x/crypto v0.61.0`, `golang.org/x/net v0.65.0`, `golang.org/x/oauth2 v0.38.0`, `uuid v1.6.0`, `yaml.v3`.

## Core Hardening Guarantees (`2efa192`)

- Per-route authentication rate limiting and login dummy-hash timing guard.
- Global HTTP security headers and SSRF-hardened outbound HTTP client.
- SQL `LIKE` pattern escaping and `SECURITY DEFINER` PostgreSQL functions (`0062`, `0069`, `0082`).
- Updated `golang.org/x/net v0.65.0`.

## Further Reading

- [Architecture Overview](../architecture/ARCHITECTURE.md)
- [Reference Index](../reference/index.md)
- [Developer Quick Start](../QUICK_START.md)
- [Contributing](../CONTRIBUTING.md)
