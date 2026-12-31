---
id: module-websites-architecture
cluster: novus-os
category: modules-modules-websites
order: 30
status: active
version: 1.2.0
title: Веб-сайты, виртуальные хосты Nginx, PHP-FPM и SSL — архитектура
description: 'Принадлежность Go Control-Plane, путь выполнения на агенте, границы данных и заметки о работе модуля websites.'
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/websites/docs/architecture.md
managed_by: sync_private_docs
---
# Веб-сайты, виртуальные хосты Nginx, PHP-FPM и SSL — архитектура

> **Статус:** Активен (Go Control-Plane) · **Режим выполнения:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Граница ответственности

- **Control-Plane (`panel-core`):** `internal/domains/runtime` (99 маршрутов `/api/websites/*` + 10 `/api/sites/*` = 109 путей OpenAPI)
- **Устаревший манифест PHP-плагина (`modules/websites/module.json`):** объявляет провайдер `Novus\Modules\Websites\ServiceProvider` и `compatibility.php: >=8.5` как исторические метаданные плагина; рабочая среда выполняется исключительно на Go (`novus-panel` / `novus-id`).
- **Слот UI:** Боковое меню (`route: /websites`, `icon: globe`, `order: 4`, `label: sidebar.websites`)
- **Зависимости:** `files` (>=1.0.0)

## Заметки по архитектуре времени выполнения

- Выполняет изменения на стороне хоста через подписанные RPC-вызовы `ExecuteWebsiteIntent` на `novus-agent` (`vhost.*`, `ssl.*`, `php.*`, `supervisor.*`, `cloudflare.*`).
- В `agent-core` `v0.8.1-dev` перед каждым применением или перезагрузкой Nginx запускается **`conflicts.go`**, отклоняющий дублирующиеся директивы `server_name`, `default_server` и конфликтующие `limit_req_zone`.
- Сертификаты ACME автоматически продлеваются каждые 12 часов через `agent-core/pkg/acme`.
- Значения классического PHP по умолчанию управляются переменными окружения `NOVUS_WEBSITE_PHP_*` и `NOVUS_PHP_INI_*` на `novus-panel`.

## Переменные окружения, влияющие на модуль

- `CLOUDFLARE_API_TOKEN`
- `NOVUS_WEBSITE_PHP_VERSION`
- `NOVUS_WEBSITE_PHP_EXTENSIONS`
- `NOVUS_PHP_INI_MEMORY_LIMIT`
- `NOVUS_PHP_INI_UPLOAD_MAX_FILESIZE`
- `NOVUS_PHP_INI_MAX_EXECUTION_TIME`

## Структура дерева исходного кода (`modules/websites/`)

| Слой | Количество файлов | Статус |
| --- | ---: | --- |
| `src/Backend/` | 14 | Устаревшая эталонная реализация на PHP |
| `src/Frontend/` | 8 | Исходники Vue / JS / CSS |
| `src/Agent/` | 0 | Логика хост-агента находится в `SGC-NOVUS/agent-core` |
| `database/` | 0 | Миграции PostgreSQL 18 (авторитетный набор в `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файлы автоматизированных тестов в репозитории этого модуля |

## Известные ограничения

- Расхождение версий и реестра: `module.json` (`1.2.0`), `registry/index.json` (`1.0.0`, устаревшее значение `install_requirements: ["nginx", "certbot", "php-fpm"]` вместо `["nginx", "php-fpm"]` на диске), `modules/CHANGELOG.md` (`1.4.0`).
- Каталог `releases/websites/1.2.0/` существует; проверьте статус подписи перед строгой установкой с проверкой подписей.
