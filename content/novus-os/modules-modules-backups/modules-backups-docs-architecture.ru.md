---
id: module-backups-architecture
cluster: novus-os
category: modules-modules-backups
order: 30
status: active
version: 1.1.0
title: "Резервные копии, снимки и учения по восстановлению — архитектура"
description: "Принадлежность Go Control-Plane, путь выполнения на агенте, границы данных и примечания к среде выполнения для модуля backups."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/backups/docs/architecture.md
managed_by: sync_private_docs
---
# Резервные копии, снимки и учения по восстановлению — архитектура

> **Статус:** Активен (Go Control-Plane) · **Режим выполнения:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Граница ответственности

- **Control-Plane (`panel-core`):** `internal/domains/backups` (18 файлов Go, 33 маршрута mux) + `internal/domains/runtime` (`GET /api/backups/storages`)
- **Устаревший манифест PHP-плагина (`modules/backups/module.json`):** объявляет провайдер `Novus\Modules\Backups\ServiceProvider` и `compatibility.php: >=8.5` как исторические метаданные плагина; рабочая среда выполнения функционирует строго на Go (`novus-panel` / `novus-id`).
- **Слот UI:** Боковая панель (`route: /backups`, `icon: archive`, `order: 9`, `label: sidebar.backups`)
- **Зависимости:** `files` (>=1.0.0)

## Архитектурные заметки о среде выполнения

- Планирование в Control-Plane выполняется в `novus-panel` тремя постоянно запущенными воркерами: `backup_tick`, `retention_purge` и `restore_drill_worker`.
- Выполнение на целевых узлах использует исходящий воркер `panel_command_worker` агента `novus-agent`, объявляющий возможность `backup.dispatch.durable.v1`.
- Артефакты сохраняются либо в локальном хранилище (`/var/backups/novus/cloud_mounts/local_vault/NOVUS_BACKUPS`), либо в настроенных удалённых облачных хранилищах.
- Ссылки на скачивание подписываются ключом `NOVUS_BACKUP_DOWNLOAD_SIGNING_KEY` и имеют ограниченный срок действия.
- Глобальный предел срока хранения определяется переменной `BACKUPS_GLOBAL_RETENTION_DAYS`.

## Переменные окружения, влияющие на этот модуль

- `BACKUPS_GLOBAL_RETENTION_DAYS`
- `NOVUS_BACKUP_DOWNLOAD_SIGNING_KEY`
- `NOVUS_BACKUP_STORAGE_PROVIDER`
- `NOVUS_BACKUP_STORAGE_BUCKET`

## Структура исходного дерева (`modules/backups/`)

| Слой | Количество файлов | Статус |
| --- | ---: | --- |
| `src/Backend/` | 9 | Устаревшая справочная реализация на PHP |
| `src/Frontend/` | 4 | Исходники Vue / JS / CSS |
| `src/Agent/` | 0 | Логика хост-агента находится в `SGC-NOVUS/agent-core` |
| `database/` | 0 | Миграции PostgreSQL 18 (авторитетный набор в `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файлы автоматических тестов в этом репозитории модулей |

## Известные оговорки

- В архиве релиза `releases/backups/1.1.0/` отсутствует файл подписи `.sig.json`; переподпишите архив перед включением `MODULES_REQUIRE_PLUGIN_SIGNATURES=1`.
- В `registry/index.json` всё ещё указана версия `1.0.0`, тогда как в `module.json` на диске — `1.1.0`.
- Устаревшие PHP-файлы в `src/Backend/` заменены реализацией `panel-core/core-go/internal/domains/backups`.
