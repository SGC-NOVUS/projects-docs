---
id: module-backups-architecture
cluster: novus-os
category: modules-modules-backups
order: 30
status: active
version: 1.1.0
title: "Резервні копії, знімки та навчання з відновлення — архітектура"
description: "Належність Go Control-Plane, шлях виконання на агенті, межі даних та примітки до середовища виконання для модуля backups."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/backups/docs/architecture.md
managed_by: sync_private_docs
---
# Резервні копії, знімки та навчання з відновлення — архітектура

> **Статус:** Активний (Go Control-Plane) · **Режим виконання:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Межа відповідальності

- **Control-Plane (`panel-core`):** `internal/domains/backups` (18 файлів Go, 33 маршрути mux) + `internal/domains/runtime` (`GET /api/backups/storages`)
- **Застарілий маніфест PHP-плагіна (`modules/backups/module.json`):** оголошує провайдер `Novus\Modules\Backups\ServiceProvider` і `compatibility.php: >=8.5` як історичні метадані плагіна; робоче середовище виконання функціонує суворо на Go (`novus-panel` / `novus-id`).
- **Слот UI:** Бічна панель (`route: /backups`, `icon: archive`, `order: 9`, `label: sidebar.backups`)
- **Залежності:** `files` (>=1.0.0)

## Архітектурні примітки щодо середовища виконання

- Планування в Control-Plane виконується в `novus-panel` трьома постійно запущеними воркерами: `backup_tick`, `retention_purge` і `restore_drill_worker`.
- Виконання на цільових вузлах використовує вихідний воркер `panel_command_worker` агента `novus-agent`, який оголошує можливість `backup.dispatch.durable.v1`.
- Артефакти зберігаються або в локальному сховищі (`/var/backups/novus/cloud_mounts/local_vault/NOVUS_BACKUPS`), або в налаштованих віддалених хмарних сховищах.
- Посилання на завантаження підписуються ключем `NOVUS_BACKUP_DOWNLOAD_SIGNING_KEY` і автоматично завершують дію після закінчення строку.
- Глобальна верхня межа строку зберігання визначається змінною `BACKUPS_GLOBAL_RETENTION_DAYS`.

## Змінні середовища, що впливають на цей модуль

- `BACKUPS_GLOBAL_RETENTION_DAYS`
- `NOVUS_BACKUP_DOWNLOAD_SIGNING_KEY`
- `NOVUS_BACKUP_STORAGE_PROVIDER`
- `NOVUS_BACKUP_STORAGE_BUCKET`

## Структура вихідного дерева (`modules/backups/`)

| Шар | Кількість файлів | Статус |
| --- | ---: | --- |
| `src/Backend/` | 9 | Застаріла довідкова реалізація на PHP |
| `src/Frontend/` | 4 | Вихідні файли Vue / JS / CSS |
| `src/Agent/` | 0 | Логіка хост-агента міститься в `SGC-NOVUS/agent-core` |
| `database/` | 0 | Міграції PostgreSQL 18 (авторитетний набір у `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файли автоматичних тестів у цьому репозиторії модулів |

## Відомі застереження

- В архіві релізу `releases/backups/1.1.0/` відсутній файл підпису `.sig.json`; перепідпишіть архів перед увімкненням `MODULES_REQUIRE_PLUGIN_SIGNATURES=1`.
- У `registry/index.json` досі зазначена версія `1.0.0`, тоді як у `module.json` на диску — `1.1.0`.
- Застарілі PHP-файли в `src/Backend/` замінено реалізацією `panel-core/core-go/internal/domains/backups`.
