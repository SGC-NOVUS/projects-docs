---
id: panel-core-module-specification
cluster: novus-os
category: panel-core-panel-core-architecture
order: 20
status: active
version: 0.12.1-dev
title: 'Специфікація модулів і доменів'
description: 'Як у NOVUS-OS організовано Go-домени серверної частини, функціональні модулі Vue 3.5, відкладені модулі v1.1 і контракти зовнішніх плагінів SGC-NOVUS/modules.'
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/architecture/MODULE_SPECIFICATION.md
managed_by: sync_private_docs
---
# Специфікація модулів і доменів

У NOVUS-OS функціональність організовано на двох узгоджених рівнях:

1. **Вбудований Go Control-Plane (`panel-core`):** 24 Go-домени в каталозі `core-go/internal/domains/` і 24 каталоги модулів Vue у `resources/js/modules/`.
2. **Зовнішній репозиторій плагінів і реєстру (`SGC-NOVUS/modules`):** декларативні маніфести (`module.json`), архіви релізів, підписи, документація, локалізації та `contracts/panel-agent-api.manifest.json`.

## Активна навігація та зіставлення модулів (`AppShell.vue`)

| Група бічного меню | Slug маршруту | URL-шлях | Модуль Vue (`resources/js/modules/`) | Домен-власник Go (`core-go/internal/domains/`) |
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
| *(меню користувача)* | `profile` | `/profile` | `Profile` | `profile`, `security` |

## Відкладені модулі та модулі поза навігацією

| Модуль | Статус у `panel-core` (`0.12.1-dev`) | Примітки |
| --- | --- | --- |
| `Bots` (`/services/bots`) | **Відкладено до v1.1** | Вилучено з `NAV_GROUPS`; `/api/bots/telegram/*` заблоковано в `audit-go-openapi` |
| `Loader` (`/network/loader-studio`) | **Відкладено до v1.1** | Вилучено з `NAV_GROUPS`; `/api/loader/*` заблоковано в `audit-go-openapi` |
| `Matrices` (`/matrices`) | **Відкладено до v1.1** | Вилучено з `NAV_GROUPS`; `/api/matrices*` заблоковано в `audit-go-openapi` |
| `Oim` | Лише CSS/бекенд | Каталог `resources/js/modules/Oim/` містить лише `style.css`; API політик міститься в `iam` |
| `Setup` | Лише CSS | Початкове встановлення виконується через `novus-installer` |
| `Nova` | Віджет | Віджет інтеграції `NovaWidget.vue` |

## Контракт маніфесту плагіна (`SGC-NOVUS/modules`)

Зовнішні модулі оголошують:

- `slug`, `version` (SemVer), `category`, `is_core`, `installable_in_setup`
- `platform_contract`: `panel-agent-api@1.0.0`
- `runtime.panel.mode`: `plugin` (замінює застарілий режим `source-overlay`)
- `permissions`: плоскі рядки можливостей (більшість модулів використовують `platform.<module>.read/.manage`; `novus-id` використовує `auth:*`; `sgc-nova` використовує `ai:*` / `docs:*`)
- `slots.sidebar.order`: унікальний цілочисельний порядок (примітка: `ims` і `monitoring` наразі збігаються на значенні `2`)
- Підписаний архів релізу (`.tar.gz`, `.sha256`, `.sig.json`), проіндексований у `registry/index.json`

Цілісність релізів модулів перевіряється за допомогою `/etc/novus/secrets/module_registry_public_keys.json` (ідентифікатор ключа `sgc-novus-modules`).
