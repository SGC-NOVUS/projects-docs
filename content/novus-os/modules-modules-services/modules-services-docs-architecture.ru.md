---
id: module-services-architecture
cluster: novus-os
category: modules-modules-services
order: 30
status: active
version: 1.2.0
title: 'Сервисы, игровые серверы Docker, узлы и сетевые каналы — архитектура'
description: 'Зона ответственности Go Control-Plane, путь выполнения агента, границы данных и замечания о среде выполнения для модуля services.'
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/services/docs/architecture.md
managed_by: sync_private_docs
---
# Сервисы, игровые серверы Docker, узлы и сетевые каналы — архитектура

> **Статус:** Активен (Go Control-Plane · API `matrices` отложен до v1.1) · **Режим среды выполнения:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Граница ответственности

- **Control-Plane (`panel-core`):** `internal/domains/instances` (41 Go-файл, 33 маршрута mux) + `internal/domains/networkchannels` (4 Go-файла, 11 маршрутов mux) + `internal/domains/runtime` (`nodes`, `client/servers`, `registry`, `steam`, `mounts`, дополнительные маршруты `instances`)
- **Устаревший манифест PHP-плагина (`modules/services/module.json`):** объявляет провайдер `Novus\Modules\Services\ServiceProvider` и `compatibility.php: >=8.5` как исторические метаданные плагина; рабочая среда выполнения функционирует строго на Go (`novus-panel` / `novus-id`).
- **Слот UI:** Боковая панель (`route: /services`, `icon: server`, `order: 3`, `label: sidebar.services`)
- **Зависимости:** `files` (>=1.0.0)

## Замечания по архитектуре среды выполнения

- Постоянные тома рабочих нагрузок хранятся на узлах в `/var/lib/novus/volumes/{games,service,web}`.
- Воркеры `panel-core`, запускаемые всегда: `reinstall_worker`, `instance_schedule_worker`, `agent_healthcheck_tick`, `install_monitor_tick`, `instance_cleanup_tick` и `console_logs_rotate_tick`.
- Переустановка с сохранением данных (Preserving Reinstall) **включена по умолчанию** (`NOVUS_AGENT_REINSTALL_EXECUTION_ENABLED=true`). Флаги переноса между узлами (все 8 `NOVUS_AGENT_INSTANCE_TRANSFER_*_ENABLED` + панельные `NOVUS_INSTANCE_TRANSFER_*_ENABLED`) по умолчанию установлены в **`false`**.
- Сопряжение узлов использует одноразовые токены `npair_<uuidv7>_<b64>` (`novus-agent generate-pairing-token --ttl-minutes 15`) и ECDSA P-256 mTLS.
- Намерение развёртывания матриц **`matrix.deploy`** работает поверх подписанного gRPC-вызова `ExecuteWebsiteIntent`, даже несмотря на то что редактор матриц в UI панели (`/api/matrices*`) отложен до v1.1.

## Переменные окружения, влияющие на модуль

- `NOVUS_AGENT_REINSTALL_EXECUTION_ENABLED` (`true`)
- `NOVUS_INSTANCE_TRANSFER_*_ENABLED` (`false`)
- `NOVUS_AGENT_INSTANCE_TRANSFER_*_ENABLED` (`false`)
- `NOVUS_LOCAL_AGENT_ID`
- `NOVUS_AGENT_TLS_CA`

## Структура исходного кода (`modules/services/`)

| Уровень | Количество файлов | Статус |
| --- | ---: | --- |
| `src/Backend/` | 87 | Устаревшая эталонная реализация на PHP |
| `src/Frontend/` | 156 | Исходники Vue / JS / CSS |
| `src/Agent/` | 0 | Логика агента хоста находится в `SGC-NOVUS/agent-core` |
| `database/` | 4 | Миграции PostgreSQL 18 (авторитетный набор находится в `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файлы автоматизированных тестов в этом репозитории модуля |

## Известные особенности и ограничения

- Четырёхстороннее расхождение версий: `module.json` (`1.2.0`), `registry/index.json` (`1.0.0`), `modules/CHANGELOG.md` (`1.2.2`), `releases/services/1.2.0/` (подписанный файл `.sig.json` присутствует).
- Редактор матриц (`src/Frontend/Matrices/`) отложен до v1.1 и исключён из `AppShell.vue` и OpenAPI 3.1.
- В каталоге `src/Frontend/Services/components/components/` присутствуют дублирующиеся вложенные компоненты мастера, а устаревший PHP-код `src/Backend/Services/Runtime/` дублирует файлы VFS/Scheduler.
