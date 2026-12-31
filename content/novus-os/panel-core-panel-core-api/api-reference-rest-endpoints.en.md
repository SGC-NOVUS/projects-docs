---
id: panel-core-rest-endpoints
cluster: novus-os
category: panel-core-panel-core-api
order: 30
status: active
version: 0.12.1-dev
title: REST API Route Map
description: Domain-grouped map of all 677 live HTTP/WebSocket route registrations
  in novus-panel (597) and standalone novus-id (80).
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/api-reference/rest_endpoints.md
managed_by: sync_private_docs
---
# REST API Route Map

The authoritative machine-readable HTTP contract is [`openapi_3.1.yaml`](openapi_3.1.yaml), verified against live Go handlers by `cd core-go && go run ./cmd/audit-go-openapi -strict`. The legacy PHP file `routes/api.php` no longer exists.

## Response Envelope

Standard API responses use deterministic JSON envelopes:

```json
{ "ok": true, "data": { } }
```

```json
{ "ok": false, "error": { "code": "ERROR_CODE", "message": "Human-readable description" } }
```

## `novus-panel` Route Groups (597 Registrations)

| Go Domain | Routes | Major Prefixes |
| --- | ---: | --- |
| `runtime` | 259 | `/api/websites/*`, `/api/instances/*`, `/api/vfs/*`, `/api/nodes/*`, `/api/dashboard/*`, `/api/novusid/*`, `/api/settings/*`, `/api/agents/*`, `/api/steam/*`, `/api/sites/*`, `/api/client/*`, `/api/integrations/*`, `/api/backup-plans/*`, `/api/v1/*`, `/api/container-fs/*`, `/api/webhooks/*`, `/api/registry/*`, `/api/branding/*`, `/api/profile/*`, `/api/mounts/*`, `/api/modules/*`, `/api/maps/*`, `/api/file-gateways/*`, `/api/terminal/*`, `/api/backups/*`, `/api/monitoring/*`, `/api/ref-options`, `/api/maintenance`, `/api/ims/*`, `/api/events` |
| `security` | 44 | `/api/auth/login`, `/api/auth/panel/login`, `/api/auth/panel/totp/verify`, `/api/auth/passkeys/*`, `/api/auth/api-keys*`, `/api/auth/sso/*`, social auth |
| `instances` | 33 | `/api/instances/*` lifecycle, reinstall, transfer, schedules, `pty-ticket`, `/ws/instances/{nid}/pty`, `/api/instances/stream` |
| `backups` | 33 | `/api/backups/*`, plans, restore drills, retention, downloads |
| `transport` | 25 | `/api/agent/*`, `/api/control/*` (agent command pull/ACK & transport streams) |
| `novusidadmin` | 25 | `/api/novusid/admin/*` (19, incl. one-click TLS/Nginx provisioning), `/api/sso/*` (6) |
| `users` | 20 | `/api/users/*` |
| `monitoring` | 19 | `/api/monitoring/*` |
| `databases` | 19 | `/api/databases/*` (incl. `restore/copy`, export) |
| `profile` | 18 | `/api/profile/*` |
| `iam` | 16 | `/api/iam/*`, roles, permissions, OIM policy groups |
| `setup` | 15 | `/api/setup/*` |
| `scheduler` | 14 | `/api/scheduler/*` |
| `nomenclature` | 11 | `/api/nomenclature/*` (`NID`, `NGP`, `NOD`) |
| `networkchannels` | 11 | `/api/network-channels/*` |
| `ims` | 11 | `/api/ims/*` |
| `settings` | 7 | `/api/settings/*` |
| `branding` | 7 | `/api/branding/*` |
| `agents` | 4 | `/api/agents/*` (incl. GitHub release check + `UpdateAgent`) |
| `dashboard` | 3 | `/api/dashboard/*` |
| `terminal` | 2 | `/api/terminal/*` |
| Health | 1 | `GET /api/health` |

## Deferred / Blocked Paths

`audit-go-openapi -strict` explicitly blocks the following deferred v1.1 routes:

- `/api/bots/telegram/*`
- `/api/loader/*`
- `/api/matrices` and `/api/matrices/*`
- `/api/agent/loader/transcode/report`

## Standalone `novus-id` Route Groups (80 Registrations)

See [Authentication & OIDC Reference](authentication.md#4-standalone-novus-id-oidc-provider-httpsiddomaincom) for `/.well-known/*`, `/oauth/*`, `/auth/*`, `/account/*`, `/api/v1/account/*`, `/assets/clients/{client_id}/logo`, and loopback-only `/health`.
