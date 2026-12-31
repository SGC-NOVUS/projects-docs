---
id: panel-core-module-specification
cluster: novus-os
category: panel-core-panel-core-architecture
order: 20
status: active
version: 0.12.1-dev
title: 'Спецификация модулей и доменов'
description: 'Как в NOVUS-OS организованы Go-домены серверной части, функциональные модули Vue 3.5, отложенные модули v1.1 и контракты внешних плагинов SGC-NOVUS/modules.'
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/architecture/MODULE_SPECIFICATION.md
managed_by: sync_private_docs
---
# Спецификация модулей и доменов

В NOVUS-OS функциональность организована на двух согласованных уровнях:

1. **Встроенный Go Control-Plane (`panel-core`):** 24 Go-домена в каталоге `core-go/internal/domains/` и 24 каталога модулей Vue в `resources/js/modules/`.
2. **Внешний репозиторий плагинов и реестра (`SGC-NOVUS/modules`):** декларативные манифесты (`module.json`), архивы релизов, подписи, документация, локализации и `contracts/panel-agent-api.manifest.json`.

## Активная навигация и сопоставление модулей (`AppShell.vue`)

| Группа бокового меню | Slug маршрута | URL-путь | Модуль Vue (`resources/js/modules/`) | Домен-владелец Go (`core-go/internal/domains/`) |
| --- | --- | --- | --- | --- |
| `overview` | `dashboard` | `/` | `Overview` | `dashboard`, `runtime` |
| `overview` | `ims` | `/service-desk` | `Ims` / `ServiceDesk` | `ims`, `runtime` |
| `overview` | `monitoring` | `/monitoring` | `Monitoring` | `monitoring`, `runtime` |
| `infrastructure` | `agents` | `/nodes` | `Nodes` / `Agents` | `agents`, `transport`, `runtime` |
| `infrastructure` | `dockers` | `/dockers/servers`, `/dockers/services` | `Services` | `instances`, `runtime` |
| `infrastructure` | `websites` | `/network` | `Websites` | `runtime`, `networkchannels` |
| `resources` | `databases` | `/databases` | `Databases` | `databases` |
| `resources` | `files` | `/files` | `Files` | `runtime` |
| `resources` | `backups` | `/backups` | `Backups` | `backups`, `runtime` |
| `system` | `users` | `/users` | `Users` | `users`, `iam` |
| `system` | `scheduler` | `/scheduler` | `Scheduler` | `scheduler` |
| `administration` | `settings` | `/settings` | `Settings`, `NovusId` | `settings`, `novusidadmin`, `branding` |
| `administration` | `security` | `/security` | `Security` | `security`, `iam` |
| `administration` | `terminal` | `/terminal` | `Terminal` | `terminal`, `runtime` |
| *(меню пользователя)* | `profile` | `/profile` | `Profile` | `profile`, `security` |

## Отложенные и не входящие в навигацию модули

| Модуль | Статус в `panel-core` (`0.12.1-dev`) | Примечания |
| --- | --- | --- |
| `Bots` (`/services/bots`) | **Отложен до v1.1** | Исключён из `NAV_GROUPS`; `/api/bots/telegram/*` заблокированы в `audit-go-openapi` |
| `Loader` (`/network/loader-studio`) | **Отложен до v1.1** | Исключён из `NAV_GROUPS`; `/api/loader/*` заблокированы в `audit-go-openapi` |
| `Matrices` (`/matrices`) | **Отложен до v1.1** | Исключён из `NAV_GROUPS`; `/api/matrices*` заблокированы в `audit-go-openapi` |
| `Oim` | Только CSS/бэкенд | Каталог `resources/js/modules/Oim/` содержит только `style.css`; API политик находится в `iam` |
| `Setup` | Только CSS | Первоначальная установка выполняется через `novus-installer` |
| `Nova` | Виджет | Виджет интеграции `NovaWidget.vue` |

## Контракт манифеста плагина (`SGC-NOVUS/modules`)

Внешние модули объявляют:

- `slug`, `version` (SemVer), `category`, `is_core`, `installable_in_setup`
- `platform_contract`: `panel-agent-api@1.0.0`
- `runtime.panel.mode`: `plugin` (заменяет устаревший режим `source-overlay`)
- `permissions`: плоские строки возможностей (большинство модулей используют `platform.<module>.read/.manage`; `novus-id` использует `auth:*`; `sgc-nova` использует `ai:*` / `docs:*`)
- `slots.sidebar.order`: уникальный целочисленный порядок (примечание: `ims` и `monitoring` в настоящее время конфликтуют на значении `2`)
- Подписанный архив релиза (`.tar.gz`, `.sha256`, `.sig.json`), проиндексированный в `registry/index.json`

Целостность релизов модулей проверяется с помощью `/etc/novus/secrets/module_registry_public_keys.json` (идентификатор ключа `sgc-novus-modules`).
