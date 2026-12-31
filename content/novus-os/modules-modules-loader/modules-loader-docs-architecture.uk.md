---
id: module-loader-architecture
cluster: novus-os
category: modules-modules-loader
order: 30
status: deferred-v1.1
version: 1.0.0
title: "Loader Studio — Архітектура"
description: "Належність у Go Control-Plane, шлях виконання на агенті, межі даних і примітки щодо середовища виконання для модуля loader."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/loader/docs/architecture.md
managed_by: sync_private_docs
---
# Loader Studio — Архітектура

> **Статус:** Відкладено до v1.1 (режим fail-closed у Go) · **Режим середовища виконання:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Межа належності

- **Control-Plane (`panel-core`):** відсутня — навмисно не включена до середовища виконання Go `panel-core`
- **Застарілий PHP-маніфест плагіна (`modules/loader/module.json`):** оголошує провайдер `Novus\Modules\Loader\ServiceProvider` і `compatibility.php: >=8.5` як історичні метадані плагіна; активне середовище виконання працює виключно на Go (`novus-panel` / `novus-id`).
- **Слот інтерфейсу:** бічна панель (`route: /loader`, `icon: download-cloud`, `order: 5`, `label: sidebar.loader`)
- **Залежності:** немає

## Примітки щодо архітектури середовища виконання

- Утиліта `panel-core/core-go/cmd/audit-go-openapi` явно блокує маршрути `/api/loader/` та `/api/agent/loader/transcode/report` як відкладені до v1.1.
- Тест `runtime/delivery/http/handlers_test.go` перевіряє відсутність усіх 11 маршрутів `/api/loader/*`.
- Компонент `AppShell.vue` виключає Loader Studio (`/network/loader-studio`) з активної навігації бічної панелі.
- Застарілі PHP-маршрути (`src/Backend/Routes/api_loader.php`) окреслюють 11 запланованих ендпоінтів для проєктів, транскодування, коротких посилань/DNS і доступів SFTP.

## Змінні середовища, що впливають на цей модуль

- Обов'язкових змінних середовища, специфічних для цього модуля, немає.

## Структура дерева вихідного коду (`modules/loader/`)

| Шар | Кількість файлів | Статус |
| --- | ---: | --- |
| `src/Backend/` | 6 | Застаріла еталонна реалізація на PHP |
| `src/Frontend/` | 3 | Вихідний код Vue / JS / CSS |
| `src/Agent/` | 0 | Логіка хост-агента міститься в `SGC-NOVUS/agent-core` |
| `database/` | 0 | Міграції PostgreSQL 18 (авторитетний набір у `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файли автоматизованих тестів у репозиторії цього модуля |

## Відомі застереження

- Відкладено до v1.1 — нуль активних маршрутів Go і нуль шляхів OpenAPI 3.1 (`paths: {}`).
- Застарілі PHP-файли в `src/Backend/` є невиконуваними довідковими артефактами.
