---
id: panel-core-rest-endpoints
cluster: novus-os
category: panel-core-panel-core-api
order: 30
status: active
version: 0.12.1-dev
title: Карта маршрутів REST API
description: 'Згрупована за доменами карта всіх 677 активних реєстрацій маршрутів HTTP/WebSocket у novus-panel (597) та автономному novus-id (80).'
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/api-reference/rest_endpoints.md
managed_by: sync_private_docs
---
# Карта маршрутів REST API

Авторитетним машиночитним HTTP-контрактом є [`openapi_3.1.yaml`](openapi_3.1.yaml), який перевіряється на відповідність робочим Go-обробникам командою `cd core-go && go run ./cmd/audit-go-openapi -strict`. Застарілий PHP-файл `routes/api.php` більше не існує.

## Конверт відповіді

Стандартні відповіді API використовують детерміновані JSON-конверти:

```json
{ "ok": true, "data": { } }
```

```json
{ "ok": false, "error": { "code": "ERROR_CODE", "message": "Human-readable description" } }
```

## Групи маршрутів `novus-panel` (597 реєстрацій)

| Go-домен | Маршрути | Основні префікси |
| --- | ---: | --- |
| `runtime` | 259 | `/api/websites/*`, `/api/instances/*`, `/api/vfs/*`, `/api/nodes/*`, `/api/dashboard/*`, `/api/novusid/*`, `/api/settings/*`, `/api/agents/*`, `/api/steam/*`, `/api/sites/*`, `/api/client/*`, `/api/integrations/*`, `/api/backup-plans/*`, `/api/v1/*`, `/api/container-fs/*`, `/api/webhooks/*`, `/api/registry/*`, `/api/branding/*`, `/api/profile/*`, `/api/mounts/*`, `/api/modules/*`, `/api/maps/*`, `/api/file-gateways/*`, `/api/terminal/*`, `/api/backups/*`, `/api/monitoring/*`, `/api/ref-options`, `/api/maintenance`, `/api/ims/*`, `/api/events` |
| `security` | 44 | `/api/auth/login`, `/api/auth/panel/login`, `/api/auth/panel/totp/verify`, `/api/auth/passkeys/*`, `/api/auth/api-keys*`, `/api/auth/sso/*`, соціальна автентифікація |
| `instances` | 33 | життєвий цикл `/api/instances/*`, перевстановлення, перенесення, розклади, `pty-ticket`, `/ws/instances/{nid}/pty`, `/api/instances/stream` |
| `backups` | 33 | `/api/backups/*`, плани, Restore Drill, строки зберігання, завантаження |
| `transport` | 25 | `/api/agent/*`, `/api/control/*` (отримання та підтвердження команд агентом, потоки транспорту) |
| `novusidadmin` | 25 | `/api/novusid/admin/*` (19, вкл. налаштування TLS/Nginx в один клік), `/api/sso/*` (6) |
| `users` | 20 | `/api/users/*` |
| `monitoring` | 19 | `/api/monitoring/*` |
| `databases` | 19 | `/api/databases/*` (вкл. `restore/copy`, експорт) |
| `profile` | 18 | `/api/profile/*` |
| `iam` | 16 | `/api/iam/*`, ролі, дозволи, групи політик OIM |
| `setup` | 15 | `/api/setup/*` |
| `scheduler` | 14 | `/api/scheduler/*` |
| `nomenclature` | 11 | `/api/nomenclature/*` (`NID`, `NGP`, `NOD`) |
| `networkchannels` | 11 | `/api/network-channels/*` |
| `ims` | 11 | `/api/ims/*` |
| `settings` | 7 | `/api/settings/*` |
| `branding` | 7 | `/api/branding/*` |
| `agents` | 4 | `/api/agents/*` (вкл. перевірку релізів GitHub + `UpdateAgent`) |
| `dashboard` | 3 | `/api/dashboard/*` |
| `terminal` | 2 | `/api/terminal/*` |
| Health | 1 | `GET /api/health` |

## Відкладені / заблоковані шляхи

Команда `audit-go-openapi -strict` явно блокує такі маршрути, відкладені до v1.1:

- `/api/bots/telegram/*`
- `/api/loader/*`
- `/api/matrices` та `/api/matrices/*`
- `/api/agent/loader/transcode/report`

## Групи маршрутів автономного `novus-id` (80 реєстрацій)

Див. [Довідник з автентифікації та OIDC](authentication.md#4-standalone-novus-id-oidc-provider-httpsiddomaincom) для маршрутів `/.well-known/*`, `/oauth/*`, `/auth/*`, `/account/*`, `/api/v1/account/*`, `/assets/clients/{client_id}/logo` і доступного лише на loopback `/health`.
