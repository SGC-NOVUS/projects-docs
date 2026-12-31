---
id: module-services-architecture
cluster: novus-os
category: modules-modules-services
order: 30
status: active
version: 1.2.0
title: 'Сервіси, ігрові сервери Docker, вузли та мережеві канали — архітектура'
description: 'Зона відповідальності Go Control-Plane, шлях виконання агента, межі даних і примітки щодо середовища виконання для модуля services.'
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/services/docs/architecture.md
managed_by: sync_private_docs
---
# Сервіси, ігрові сервери Docker, вузли та мережеві канали — архітектура

> **Статус:** Активний (Go Control-Plane · API `matrices` відкладено до v1.1) · **Режим середовища виконання:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Межа відповідальності

- **Control-Plane (`panel-core`):** `internal/domains/instances` (41 Go-файл, 33 маршрути mux) + `internal/domains/networkchannels` (4 Go-файли, 11 маршрутів mux) + `internal/domains/runtime` (`nodes`, `client/servers`, `registry`, `steam`, `mounts`, додаткові маршрути `instances`)
- **Застарілий маніфест PHP-плагіна (`modules/services/module.json`):** оголошує провайдер `Novus\Modules\Services\ServiceProvider` і `compatibility.php: >=8.5` як історичні метадані плагіна; робоче середовище виконання функціонує суто на Go (`novus-panel` / `novus-id`).
- **Слот UI:** Бічна панель (`route: /services`, `icon: server`, `order: 3`, `label: sidebar.services`)
- **Залежності:** `files` (>=1.0.0)

## Примітки щодо архітектури середовища виконання

- Постійні томи робочих навантажень зберігаються на вузлах у `/var/lib/novus/volumes/{games,service,web}`.
- Воркери `panel-core`, які запускаються завжди: `reinstall_worker`, `instance_schedule_worker`, `agent_healthcheck_tick`, `install_monitor_tick`, `instance_cleanup_tick` і `console_logs_rotate_tick`.
- Перевстановлення зі збереженням даних (Preserving Reinstall) **увімкнено типово** (`NOVUS_AGENT_REINSTALL_EXECUTION_ENABLED=true`). Прапорці перенесення між вузлами (усі 8 `NOVUS_AGENT_INSTANCE_TRANSFER_*_ENABLED` + панельні `NOVUS_INSTANCE_TRANSFER_*_ENABLED`) типово встановлені у **`false`**.
- Спарювання вузлів використовує одноразові токени `npair_<uuidv7>_<b64>` (`novus-agent generate-pairing-token --ttl-minutes 15`) і ECDSA P-256 mTLS.
- Намір розгортання матриць **`matrix.deploy`** працює поверх підписаного gRPC-виклику `ExecuteWebsiteIntent`, попри те що редактор матриць в UI панелі (`/api/matrices*`) відкладено до v1.1.

## Змінні середовища, що впливають на модуль

- `NOVUS_AGENT_REINSTALL_EXECUTION_ENABLED` (`true`)
- `NOVUS_INSTANCE_TRANSFER_*_ENABLED` (`false`)
- `NOVUS_AGENT_INSTANCE_TRANSFER_*_ENABLED` (`false`)
- `NOVUS_LOCAL_AGENT_ID`
- `NOVUS_AGENT_TLS_CA`

## Структура вихідного коду (`modules/services/`)

| Рівень | Кількість файлів | Статус |
| --- | ---: | --- |
| `src/Backend/` | 87 | Застаріла еталонна реалізація на PHP |
| `src/Frontend/` | 156 | Вихідний код Vue / JS / CSS |
| `src/Agent/` | 0 | Логіка агента хоста розміщена в `SGC-NOVUS/agent-core` |
| `database/` | 4 | Міграції PostgreSQL 18 (авторитетний набір у `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файли автоматизованих тестів у цьому репозиторії модуля |

## Відомі особливості та обмеження

- Чотиристороннє розходження версій: `module.json` (`1.2.0`), `registry/index.json` (`1.0.0`), `modules/CHANGELOG.md` (`1.2.2`), `releases/services/1.2.0/` (підписаний файл `.sig.json` наявний).
- Редактор матриць (`src/Frontend/Matrices/`) відкладено до v1.1 та вилучено з `AppShell.vue` й OpenAPI 3.1.
- У каталозі `src/Frontend/Services/components/components/` наявні дубльовані вкладені компоненти майстра, а застарілий PHP-код `src/Backend/Services/Runtime/` дублює файли VFS/Scheduler.
