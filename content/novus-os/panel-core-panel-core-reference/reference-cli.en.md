---
id: panel-core-cli-reference
cluster: novus-os
category: panel-core-panel-core-reference
order: 10
status: active
version: 0.12.1-dev
title: CLI Reference (novus-panel & novus-id)
description: Every command-line flag and administrative subcommand exposed by the
  novus-panel and novus-id Go binaries.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/reference/cli.md
managed_by: sync_private_docs
---
# CLI Reference (`novus-panel` & `novus-id`)

Verified directly against `core-go/cmd/novus-panel/main.go` and `core-go/cmd/novus-id/main.go`.

When invoking administrative commands in production, run them as the owning service user (`novus` or `novus_id`) with the service environment loaded so secrets stay isolated.

## `novus-panel` (`/usr/local/bin/novus-panel`)

| Command / Flag | Description | Exit / Notes |
| --- | --- | --- |
| *(no args)* | Starts the panel HTTP/WebSocket server in non-production mode (default `:8081`) | Runs until `SIGINT`/`SIGTERM` |
| `--production` | Starts the panel server with strict production checks enabled | Used by `novus-panel.service` |
| `--version` | Prints `novus-panel <releaseVersion>` (or `dev` if unset) | Exits `0` |
| `--check` | Validates configuration and dependencies without binding the HTTP port | Exits non-zero on misconfig |
| `--check-production-config <listen-addr> [local-peer]` | Validates production configuration and verifies `NOVUS_PANEL_HTTP_ADDR == <listen-addr>` | Optional `local-peer` mode |
| `bootstrap-passkey <identity-nid>` | Registers the first Go WebAuthn Passkey for an identity (reads JSON from `stdin`, writes result to `stdout`) | Needed before promoting/using `system_admin` |
| `audit-oim-cutover` | Audits OIM policy cutover readiness | Exits `3` if blocked |
| `audit-node-credentials` | Audits node credential encryption state | Exits `3` if blocked |
| `seal-node-grpc-secrets --apply` | Encrypts/seals node gRPC master secrets using `node.kek` | Executed by `novus-installer` at step 14 |
| `seal-node-legacy-keys --apply` | Seals legacy node keys using `node.kek` | One-time migration utility |
| `restore-node-legacy-keys --apply` | Restores legacy node keys from sealed storage | Rollback utility |
| `rotate-master-key [flags]` | Rotates the sealed control-plane master key (`master.sealed`) | Run with off-host backup first |
| `branding-seed [flags]` | Seeds default branding configuration in PostgreSQL | Idempotent |
| `seed-ref-options [--force]` | Seeds reference catalog options | Executed by `novus-installer` at step 14 |

### Auxiliary Binaries (`core-go/cmd/`)

| Binary | Usage | Purpose |
| --- | --- | --- |
| `audit-go-openapi` | `go run ./cmd/audit-go-openapi -strict` | Verifies Go route registrations match `docs/api-reference/openapi_3.1.yaml` and blocks deferred `bots`/`loader`/`matrices` paths |
| `novus-import-mounts` | Uses `NOVUS_MOUNT_IMPORT_POSTGRES_DSN` | Imports storage mount records into PostgreSQL |

## `novus-id` (`/usr/local/bin/novus-id`)

> **Database requirement:** `NOVUS_ID_HTTP_ADDR` must be a **loopback** `ip:port` (default `127.0.0.1:18086`), and `NOVUS_ID_POSTGRES_DSN` must target database `novus_id`.

| Command / Flag | Description | Notes |
| --- | --- | --- |
| *(no args)* | Starts the standalone OIDC IdP HTTP server | Used by `novus-id.service` |
| `--check` | Validates embedded templates, SPA bundle, loopback address, and `novus_id` DSN | Used in `ExecStartPre` of `novus-id.service` |
| `audit-legacy-cutover` | Reports legacy IdP cutover status | Read-only check |
| `import-panel-totp [--apply]` | Previews (or applies with `--apply`) importing panel TOTP secrets into `novus_id` | Uses `NOVUS_ID_LEGACY_TOTP_SECRET_FILE` |
| `recover-panel-password <nid>` | Interactive terminal password recovery for `<nid>` (e.g., `NID-0000000`) | **Requires local Unix socket `/var/run/postgresql:5432`** |
| `set-legacy-password <nid>` | Sets legacy password hash interactively for `<nid>` | Requires local Unix socket `/var/run/postgresql:5432` |
| `client-register <id> <redirect-uri>` | Registers an OIDC client and prints its generated secret | One-time secret output |
| `client-rotate <id> <redirect-uri>` | Rotates an OIDC client's secret and updates redirect URI | Invalidates previous secret |
