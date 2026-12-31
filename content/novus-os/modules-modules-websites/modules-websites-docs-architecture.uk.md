---
id: module-websites-architecture
cluster: novus-os
category: modules-modules-websites
order: 30
status: active
version: 1.2.0
title: Вебсайти, віртуальні хости Nginx, PHP-FPM і SSL — архітектура
description: 'Належність Go Control-Plane, шлях виконання на агенті, межі даних і нотатки щодо роботи модуля websites.'
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/websites/docs/architecture.md
managed_by: sync_private_docs
---
# Вебсайти, віртуальні хости Nginx, PHP-FPM і SSL — архітектура

> **Статус:** Активний (Go Control-Plane) · **Режим виконання:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Межа відповідальності

- **Control-Plane (`panel-core`):** `internal/domains/runtime` (99 маршрутів `/api/websites/*` + 10 `/api/sites/*` = 109 шляхів OpenAPI)
- **Застарілий маніфест PHP-плагіна (`modules/websites/module.json`):** оголошує провайдер `Novus\Modules\Websites\ServiceProvider` і `compatibility.php: >=8.5` як історичні метадані плагіна; робоче середовище виконується виключно на Go (`novus-panel` / `novus-id`).
- **Слот UI:** Бічне меню (`route: /websites`, `icon: globe`, `order: 4`, `label: sidebar.websites`)
- **Залежності:** `files` (>=1.0.0)

## Нотатки щодо архітектури часу виконання

- Виконує зміни на боці хоста через підписані RPC-виклики `ExecuteWebsiteIntent` на `novus-agent` (`vhost.*`, `ssl.*`, `php.*`, `supervisor.*`, `cloudflare.*`).
- У `agent-core` `v0.8.1-dev` перед кожним застосуванням або перезавантаженням Nginx запускається **`conflicts.go`**, що відхиляє дубльовані директиви `server_name`, `default_server` і конфліктні `limit_req_zone`.
- Сертифікати ACME автоматично подовжуються кожні 12 годин через `agent-core/pkg/acme`.
- Типові значення класичного PHP керуються змінними середовища `NOVUS_WEBSITE_PHP_*` і `NOVUS_PHP_INI_*` на `novus-panel`.

## Змінні середовища, що впливають на модуль

- `CLOUDFLARE_API_TOKEN`
- `NOVUS_WEBSITE_PHP_VERSION`
- `NOVUS_WEBSITE_PHP_EXTENSIONS`
- `NOVUS_PHP_INI_MEMORY_LIMIT`
- `NOVUS_PHP_INI_UPLOAD_MAX_FILESIZE`
- `NOVUS_PHP_INI_MAX_EXECUTION_TIME`

## Структура дерева вихідного коду (`modules/websites/`)

| Шар | Кількість файлів | Статус |
| --- | ---: | --- |
| `src/Backend/` | 14 | Застаріла еталонна реалізація на PHP |
| `src/Frontend/` | 8 | Вихідні файли Vue / JS / CSS |
| `src/Agent/` | 0 | Логіка хост-агента міститься в `SGC-NOVUS/agent-core` |
| `database/` | 0 | Міграції PostgreSQL 18 (авторитетний набір у `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файли автоматизованих тестів у репозиторії цього модуля |

## Відомі обмеження

- Розбіжність версій і реєстру: `module.json` (`1.2.0`), `registry/index.json` (`1.0.0`, застаріле значення `install_requirements: ["nginx", "certbot", "php-fpm"]` замість `["nginx", "php-fpm"]` на диску), `modules/CHANGELOG.md` (`1.4.0`).
- Каталог `releases/websites/1.2.0/` існує; перевірте статус підпису перед суворим встановленням із перевіркою підписів.
