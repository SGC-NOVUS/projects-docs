---
id: module-loader-architecture
cluster: novus-os
category: modules-modules-loader
order: 30
status: deferred-v1.1
version: 1.0.0
title: "Loader Studio — Архитектура"
description: "Владение в Go Control-Plane, путь выполнения на агенте, границы данных и примечания по среде выполнения для модуля loader."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/loader/docs/architecture.md
managed_by: sync_private_docs
---
# Loader Studio — Архитектура

> **Статус:** Отложен до v1.1 (режим fail-closed в Go) · **Режим среды выполнения:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Граница владения

- **Control-Plane (`panel-core`):** отсутствует — намеренно не включён в среду выполнения Go `panel-core`
- **Устаревший PHP-манифест плагина (`modules/loader/module.json`):** объявляет провайдер `Novus\Modules\Loader\ServiceProvider` и `compatibility.php: >=8.5` как исторические метаданные плагина; активная среда выполнения работает строго на Go (`novus-panel` / `novus-id`).
- **Слот интерфейса:** боковая панель (`route: /loader`, `icon: download-cloud`, `order: 5`, `label: sidebar.loader`)
- **Зависимости:** нет

## Примечания по архитектуре среды выполнения

- Утилита `panel-core/core-go/cmd/audit-go-openapi` явно блокирует маршруты `/api/loader/` и `/api/agent/loader/transcode/report` как отложенные до v1.1.
- Тест `runtime/delivery/http/handlers_test.go` проверяет отсутствие всех 11 маршрутов `/api/loader/*`.
- Компонент `AppShell.vue` исключает Loader Studio (`/network/loader-studio`) из активной навигации боковой панели.
- Устаревшие PHP-маршруты (`src/Backend/Routes/api_loader.php`) описывают 11 запланированных эндпоинтов для проектов, транскодирования, коротких ссылок/DNS и доступов SFTP.

## Переменные окружения, влияющие на этот модуль

- Обязательных переменных окружения, специфичных для этого модуля, нет.

## Структура дерева исходного кода (`modules/loader/`)

| Слой | Количество файлов | Статус |
| --- | ---: | --- |
| `src/Backend/` | 6 | Устаревшая эталонная реализация на PHP |
| `src/Frontend/` | 3 | Исходный код Vue / JS / CSS |
| `src/Agent/` | 0 | Логика хост-агента находится в `SGC-NOVUS/agent-core` |
| `database/` | 0 | Миграции PostgreSQL 18 (авторитетный набор в `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файлы автоматических тестов в репозитории этого модуля |

## Известные ограничения

- Отложен до v1.1 — ноль активных маршрутов Go и ноль путей OpenAPI 3.1 (`paths: {}`).
- Устаревшие PHP-файлы в `src/Backend/` являются неисполняемыми справочными артефактами.
