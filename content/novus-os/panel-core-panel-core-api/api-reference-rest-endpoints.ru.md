---
id: panel-core-rest-endpoints
cluster: novus-os
category: panel-core-panel-core-api
order: 30
status: active
version: 0.12.1-dev
title: Карта маршрутов REST API
description: 'Сгруппированная по доменам карта всех 677 активных регистраций маршрутов HTTP/WebSocket в novus-panel (597) и автономном novus-id (80).'
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/api-reference/rest_endpoints.md
managed_by: sync_private_docs
---
# Карта маршрутов REST API

Авторитетным машиночитаемым HTTP-контрактом является [`openapi_3.1.yaml`](openapi_3.1.yaml), проверяемый на соответствие рабочим Go-обработчикам командой `cd core-go && go run ./cmd/audit-go-openapi -strict`. Устаревший PHP-файл `routes/api.php` больше не существует.

## Конверт ответа

Стандартные ответы API используют детерминированные JSON-конверты:

```json
{ "ok": true, "data": { } }
```

```json
{ "ok": false, "error": { "code": "ERROR_CODE", "message": "Human-readable description" } }
```

## Группы маршрутов `novus-panel` (597 регистраций)

| Go-домен | Маршруты | Основные префиксы |
| --- | ---: | --- |
| `runtime` | 259 | `/api/websites/*`, `/api/instances/*`, `/api/vfs/*`, `/api/nodes/*`, `/api/dashboard/*`, `/api/novusid/*`, `/api/settings/*`, `/api/agents/*`, `/api/steam/*`, `/api/sites/*`, `/api/client/*`, `/api/integrations/*`, `/api/backup-plans/*`, `/api/v1/*`, `/api/container-fs/*`, `/api/webhooks/*`, `/api/registry/*`, `/api/branding/*`, `/api/profile/*`, `/api/mounts/*`, `/api/modules/*`, `/api/maps/*`, `/api/file-gateways/*`, `/api/terminal/*`, `/api/backups/*`, `/api/monitoring/*`, `/api/ref-options`, `/api/maintenance`, `/api/ims/*`, `/api/events` |
| `security` | 44 | `/api/auth/login`, `/api/auth/panel/login`, `/api/auth/panel/totp/verify`, `/api/auth/passkeys/*`, `/api/auth/api-keys*`, `/api/auth/sso/*`, социальная аутентификация |
| `instances` | 33 | жизненный цикл `/api/instances/*`, переустановка, перенос, расписания, `pty-ticket`, `/ws/instances/{nid}/pty`, `/api/instances/stream` |
| `backups` | 33 | `/api/backups/*`, планы, Restore Drill, сроки хранения, скачивания |
| `transport` | 25 | `/api/agent/*`, `/api/control/*` (получение и подтверждение команд агентом, потоки транспорта) |
| `novusidadmin` | 25 | `/api/novusid/admin/*` (19, вкл. настройку TLS/Nginx в один клик), `/api/sso/*` (6) |
| `users` | 20 | `/api/users/*` |
| `monitoring` | 19 | `/api/monitoring/*` |
| `databases` | 19 | `/api/databases/*` (вкл. `restore/copy`, экспорт) |
| `profile` | 18 | `/api/profile/*` |
| `iam` | 16 | `/api/iam/*`, роли, разрешения, группы политик OIM |
| `setup` | 15 | `/api/setup/*` |
| `scheduler` | 14 | `/api/scheduler/*` |
| `nomenclature` | 11 | `/api/nomenclature/*` (`NID`, `NGP`, `NOD`) |
| `networkchannels` | 11 | `/api/network-channels/*` |
| `ims` | 11 | `/api/ims/*` |
| `settings` | 7 | `/api/settings/*` |
| `branding` | 7 | `/api/branding/*` |
| `agents` | 4 | `/api/agents/*` (вкл. проверку релизов GitHub + `UpdateAgent`) |
| `dashboard` | 3 | `/api/dashboard/*` |
| `terminal` | 2 | `/api/terminal/*` |
| Health | 1 | `GET /api/health` |

## Отложенные / заблокированные пути

Команда `audit-go-openapi -strict` явно блокирует следующие маршруты, отложенные до v1.1:

- `/api/bots/telegram/*`
- `/api/loader/*`
- `/api/matrices` и `/api/matrices/*`
- `/api/agent/loader/transcode/report`

## Группы маршрутов автономного `novus-id` (80 регистраций)

См. [Справочник по аутентификации и OIDC](authentication.md#4-standalone-novus-id-oidc-provider-httpsiddomaincom) для маршрутов `/.well-known/*`, `/oauth/*`, `/auth/*`, `/account/*`, `/api/v1/account/*`, `/assets/clients/{client_id}/logo` и доступного только на loopback `/health`.
