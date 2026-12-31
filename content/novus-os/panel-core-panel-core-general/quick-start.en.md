---
id: panel-core-quick-start
cluster: novus-os
category: panel-core-panel-core-general
order: 15
status: active
version: 0.12.1-dev
title: Developer & Local Quick Start
description: Build, test, validate, and run the Go panel-core control plane, standalone
  novus-id IdP, email templates, and Vue 3.5 frontend locally.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/QUICK_START.md
managed_by: sync_private_docs
---
# Developer & Local Quick Start

This guide replaces the legacy PHP/Composer instructions. `panel-core` builds two Go binaries (`novus-panel` and `novus-id`) with embedded Vue 3.5 SPAs.

## Prerequisites

- **Go:** `1.27` (`core-go/go.mod`; release CI uses `1.27.5`)
- **Node.js / npm:** Node `>=26.1.0 <27`, npm `>=11.13.0 <12` (build-time only; not needed on production hosts)
- **PostgreSQL:** `18.x` (databases `novus_os`, `novus_id`, `novus_sd`)
- **Optional:** `garble@v0.18.0` for obfuscated production `novus-panel` release builds

## 1. Install Frontend Dependencies & Build Assets

```bash
npm ci
npm run emails:compile   # compiles resources/emails/ into Go templates
npm run build            # builds Vue 3.5 / Vite 8 / Tailwind 4.3 bundle
```

Verify the `novus-id` SPA manifest exists at `core-go/internal/domains/novusid/web/dist/.vite/manifest.json`.

## 2. Apply PostgreSQL Migrations

```bash
export NOVUS_POSTGRES_DSN="postgres://novus_panel@127.0.0.1:5432/novus_os?sslmode=disable"
export NOVUS_ID_POSTGRES_DSN="postgres://novus_id@127.0.0.1:5432/novus_id?sslmode=disable"
export NOVUS_SD_POSTGRES_DSN="postgres://novus_panel@127.0.0.1:5432/novus_sd?sslmode=disable"
export NOVUS_PG_MIGRATIONS_DIR="$(pwd)/database/migrations_pg"

bash deploy/migrate-postgres.sh
```

*(Note: `database/migrations_pg/` contains 83 SQL files `0001`–`0082`, including two files sharing the `0024_` prefix: `0024_novus_os_vfs_upload_sessions_pg18.sql` and `0024_panel_backup_artifacts_pg18.sql`.)*

## 3. Run Go Validation & Tests

```bash
cd core-go
go test ./... -count=1
go vet ./...
go run ./cmd/audit-go-openapi -strict
```

## 4. Build & Run Binaries

```bash
cd core-go
go build -o /tmp/novus-panel ./cmd/novus-panel
go build -o /tmp/novus-id ./cmd/novus-id

# Config sanity checks
/tmp/novus-id --check
/tmp/novus-panel --check
```

Default non-production bind addresses:
- `novus-panel`: `:8081` (production template uses `127.0.0.1:18080`; `novus-installer` configures `127.0.0.1:18087`)
- `novus-id`: `127.0.0.1:18086` (must be loopback)

## 5. Production Release Build

Production tarballs (`novus-panel-go-linux-{amd64,arm64}.tar.gz`) are built via `deploy/release/build_go_release.sh`, which compiles email templates, builds the Panel SPA into `core-go/web/dist`, verifies the `novus-id` SPA, builds `garble`-obfuscated `novus-panel` and standard `novus-id`, and bundles `deploy/` + `database/migrations_pg/`.
