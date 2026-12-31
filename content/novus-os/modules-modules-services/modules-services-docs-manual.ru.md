---
id: module-services-manual
cluster: novus-os
category: modules-modules-services
order: 40
status: active
version: 1.2.0
title: 'Сервисы, игровые серверы Docker, узлы и сетевые каналы — руководство пользователя и оператора'
description: 'Права доступа, пошаговые рабочие процессы, переменные конфигурации и устранение неполадок для модуля services.'
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/services/docs/manual.md
managed_by: sync_private_docs
---
# Сервисы, игровые серверы Docker, узлы и сетевые каналы — руководство пользователя и оператора

> **Статус:** Активен (Go Control-Plane · API `matrices` отложен до v1.1) · **ID модуля:** `services` · **Версия:** `1.2.0`

## 1. Обзор

Базовый модуль оркестрации рабочих нагрузок, управляющий игровыми серверами и сервисными приложениями Docker, сопряжёнными узлами `novus-agent` (регистрация, проверка состояния, жизненный цикл ОС, проверка релизов GitHub и `UpdateAgent`), пулами и псевдонимами сетевых каналов, интеграциями Steam GSLT/Workshop, подписанным реестром модулей, переустановкой с сохранением данных (Preserving Reinstall), переносом между узлами (по умолчанию отключён) и точками монтирования хранилищ. Примечание: **редактор матриц (Matrices Editor)** (`/matrices`, `/api/matrices*`) отложен до v1.1.

## 2. Необходимые права доступа и сопоставление ролей

### Активные права среды выполнения Go (миграции `panel-core` `0014`, `0029`, `0042`)

- `platform.instances.read`
- `platform.instances.write`
- `platform.instances.admin`
- `platform.agents.read`
- `instance.{read,console,files.*,power.*,backups.*,settings.*,admin}`
- `platform.registry.{read,admin}` (`0029`, **прямые назначения ролям не засеяны**)

> **Примечание о заполнении ролей:** В `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` наследует `viewer` и **не получает прямых дополнительных прав**, пока администратор явно не назначит разрешения `platform.database.*`.

### Устаревшие строки, объявленные в `module.json`

- `platform.instances.read`
- `platform.instances.manage`
- `platform.nodes.read`
- `platform.nodes.manage`

Критические изменяющие операции могут возвращать HTTP **`423 step_up_required`**, запрашивая повторную проверку TOTP MFA перед повтором запроса.

## 3. Пошаговый рабочий процесс оператора

1. **Сопряжение узла:** Выполните `sudo novus-agent generate-pairing-token --ttl-minutes 15` на удалённом узле, откройте **Инфраструктура -> Узлы -> Добавить узел**, введите `node2.domain.com:9443` и токен, затем убедитесь, что статус сменился на `online`.
2. **Создание сервера или сервиса:** Откройте **Инфраструктура -> Dockers -> Серверы** (или **Сервисы**), выберите узел, образ, CPU, RAM и порты (`CheckPorts` / `AllocatePorts`) и выполните развёртывание.
3. **Управление питанием и расписаниями:** Используйте действия «Запустить / Остановить / Перезапустить / Принудительно завершить» или настройте автоматические расписания (`instance_schedule_worker`).
4. **Обновление агента:** Откройте карточку узла, нажмите **Проверить обновления** (`SGC-NOVUS/agent`), проверьте совместимость и нажмите **Обновить агента** (выполняется проверка SHA-256 и сохраняется резервная копия `.bak` для отката).
5. **Выделение сетевых каналов:** Управляйте переиспользуемыми пулами IP/портов, назначайте основные и резервные конечные точки и переключайте их без пересборки контейнера.

## 4. Переменные окружения и параметры среды выполнения

- `NOVUS_AGENT_REINSTALL_EXECUTION_ENABLED` (`true`)
- `NOVUS_INSTANCE_TRANSFER_*_ENABLED` (`false`)
- `NOVUS_AGENT_INSTANCE_TRANSFER_*_ENABLED` (`false`)
- `NOVUS_LOCAL_AGENT_ID`
- `NOVUS_AGENT_TLS_CA`

## 5. Активные конечные точки Control-Plane (101 путь)

Полные схемы запросов и ответов, а также определения компонентов приведены в [openapi.yaml](openapi.yaml).

| Метод(ы) | Путь | Описание |
| --- | --- | --- |
| `GET` | `/api/client/servers` | GET /api/client/servers |
| `POST` | `/api/client/servers/files/pull` | POST /api/client/servers/files/pull |
| `POST` | `/api/client/servers/power` | POST /api/client/servers/power |
| `POST` | `/api/client/servers/settings/description` | POST /api/client/servers/settings/description |
| `POST` | `/api/client/servers/settings/docker-image` | POST /api/client/servers/settings/docker-image |
| `POST` | `/api/client/servers/settings/reinstall` | POST /api/client/servers/settings/reinstall |
| `POST` | `/api/client/servers/settings/rename` | POST /api/client/servers/settings/rename |
| `POST` | `/api/client/servers/settings/startup` | POST /api/client/servers/settings/startup |
| `GET` | `/api/client/servers/show` | GET /api/client/servers/show |
| `GET`, `POST` | `/api/instances` | *(см. `openapi.yaml`)* |
| `GET` | `/api/instances/activity` | GET /api/instances/activity |
| `POST` | `/api/instances/adopt` | POST /api/instances/adopt |
| `POST` | `/api/instances/create` | Создание контейнера на узле агента |
| `POST` | `/api/instances/delete` | *(см. `openapi.yaml`)* |
| `GET` | `/api/instances/discovery` | *(см. `openapi.yaml`)* |
| `GET` | `/api/instances/jobs` | *(см. `openapi.yaml`)* |
| `GET` | `/api/instances/map-icon` | GET /api/instances/map-icon |
| `POST` | `/api/instances/map-icon/upload` | POST /api/instances/map-icon/upload |
| `GET` | `/api/instances/mounts` | GET /api/instances/mounts |
| `POST` | `/api/instances/power` | POST /api/instances/power |
| `GET` | `/api/instances/preview` | *(см. `openapi.yaml`)* |
| `GET` | `/api/instances/profile` | *(см. `openapi.yaml`)* |
| `POST` | `/api/instances/profile/dependencies` | *(см. `openapi.yaml`)* |
| `POST` | `/api/instances/profile/ports` | *(см. `openapi.yaml`)* |
| `POST` | `/api/instances/profile/resources` | *(см. `openapi.yaml`)* |
| `POST` | `/api/instances/profile/steam` | *(см. `openapi.yaml`)* |
| `POST` | `/api/instances/provision` | *(см. `openapi.yaml`)* |
| `GET` | `/api/instances/provision-log` | Чтение записанных этапов создания контейнера |
| `POST` | `/api/instances/rebuild-image` | POST /api/instances/rebuild-image |
| `POST` | `/api/instances/reinstall` | Постановка в очередь замены контейнера с сохранением данных |
| `GET` | `/api/instances/reinstall/status` | Чтение статуса переустановки с сохранением данных |
| `GET` | `/api/instances/schedules` | GET /api/instances/schedules |
| `POST` | `/api/instances/schedules/create` | POST /api/instances/schedules/create |
| `POST` | `/api/instances/schedules/delete` | POST /api/instances/schedules/delete |
| `POST` | `/api/instances/schedules/execute` | POST /api/instances/schedules/execute |
| `POST` | `/api/instances/schedules/update` | POST /api/instances/schedules/update |
| `GET` | `/api/instances/sftp-grants` | GET /api/instances/sftp-grants |
| `POST` | `/api/instances/sftp-grants/revoke` | POST /api/instances/sftp-grants/revoke |
| `POST` | `/api/instances/sftp-grants/upsert` | POST /api/instances/sftp-grants/upsert |
| `GET` | `/api/instances/show` | GET /api/instances/show |
| `POST` | `/api/instances/state` | POST /api/instances/state |
| `GET` | `/api/instances/stats` | GET /api/instances/stats |
| `GET` | `/api/instances/stream` | GET /api/instances/stream |
| `GET` | `/api/instances/subusers` | GET /api/instances/subusers |
| `POST` | `/api/instances/subusers/grant` | POST /api/instances/subusers/grant |
| `POST` | `/api/instances/subusers/revoke` | POST /api/instances/subusers/revoke |
| `POST` | `/api/instances/suspend` | POST /api/instances/suspend |
| `GET` | `/api/instances/transfers` | GET /api/instances/transfers |
| `POST` | `/api/instances/transfers/cancel` | POST /api/instances/transfers/cancel |
| `POST` | `/api/instances/transfers/handoff` | Переключение, восстановление или активация ограниченного переноса экземпляра |
| `POST` | `/api/instances/transfers/initiate` | POST /api/instances/transfers/initiate |
| `POST` | `/api/instances/transfers/return` | Постановка в очередь возврата остановленного экземпляра после завершённого переноса |
| `GET` | `/api/instances/unbound-volumes` | GET /api/instances/unbound-volumes |
| `POST` | `/api/instances/unsuspend` | POST /api/instances/unsuspend |
| `POST` | `/api/instances/update` | POST /api/instances/update |
| `GET` | `/api/mounts` | GET /api/mounts |
| `POST` | `/api/mounts/create` | POST /api/mounts/create |
| `POST` | `/api/mounts/delete` | POST /api/mounts/delete |
| `POST` | `/api/mounts/update` | POST /api/mounts/update |
| `POST` | `/api/network-channels/assign` | POST /api/network-channels/assign |
| `POST` | `/api/network-channels/bulk-release` | POST /api/network-channels/bulk-release |
| `POST` | `/api/network-channels/create` | POST /api/network-channels/create |
| `POST` | `/api/network-channels/create-batch` | POST /api/network-channels/create-batch |
| `POST` | `/api/network-channels/delete` | POST /api/network-channels/delete |
| `GET` | `/api/network-channels/list` | GET /api/network-channels/list |
| `GET` | `/api/network-channels/node-summary` | GET /api/network-channels/node-summary |
| `GET` | `/api/network-channels/preview-allocation` | GET /api/network-channels/preview-allocation |
| `POST` | `/api/network-channels/swap` | POST /api/network-channels/swap |
| `POST` | `/api/network-channels/unbind` | POST /api/network-channels/unbind |
| `POST` | `/api/network-channels/update` | POST /api/network-channels/update |
| `GET`, `PUT` | `/api/nodes/{node_id}/network-quota` | GET /api/nodes/{node_id}/network-quota |
| `GET` | `/api/nodes/{node_id}/os-lifecycle` | GET /api/nodes/{node_id}/os-lifecycle |
| `POST` | `/api/nodes/{node_id}/os-lifecycle/apply` | POST /api/nodes/{node_id}/os-lifecycle/apply |
| `POST` | `/api/nodes/{node_id}/os-lifecycle/check` | POST /api/nodes/{node_id}/os-lifecycle/check |
| `GET` | `/api/nodes/{node_id}/os-lifecycle/maintenance` | GET /api/nodes/{node_id}/os-lifecycle/maintenance |
| `POST` | `/api/nodes/{node_id}/os-lifecycle/maintenance/execute` | POST /api/nodes/{node_id}/os-lifecycle/maintenance/execute |
| `GET` | `/api/nodes/{node_id}/os-lifecycle/packages` | GET /api/nodes/{node_id}/os-lifecycle/packages |
| `PUT` | `/api/nodes/{node_id}/os-lifecycle/policy` | PUT /api/nodes/{node_id}/os-lifecycle/policy |
| `GET` | `/api/nodes/{node_id}/os-lifecycle/runtimes` | GET /api/nodes/{node_id}/os-lifecycle/runtimes |
| `GET`, `POST` | `/api/nodes/{node_id}/os-lifecycle/snapshots` | GET /api/nodes/{node_id}/os-lifecycle/snapshots |
| `DELETE` | `/api/nodes/{node_id}/os-lifecycle/snapshots/{uuid}` | DELETE /api/nodes/{node_id}/os-lifecycle/snapshots/{uuid} |
| `POST` | `/api/nodes/{node_id}/os-lifecycle/snapshots/{uuid}/restore` | POST /api/nodes/{node_id}/os-lifecycle/snapshots/{uuid}/restore |
| `POST` | `/api/nodes/{node_id}/os-lifecycle/upgrade` | POST /api/nodes/{node_id}/os-lifecycle/upgrade |
| `POST` | `/api/nodes/{node_id}/runtime/placement/federation/dispatch` | POST /api/nodes/{node_id}/runtime/placement/federation/dispatch |
| `POST` | `/api/nodes/{node_id}/runtime/placement/federation/dispatch-plan` | POST /api/nodes/{node_id}/runtime/placement/federation/dispatch-plan |
| `POST` | `/api/nodes/{node_id}/runtime/vm/create` | POST /api/nodes/{node_id}/runtime/vm/create |
| `POST` | `/api/nodes/{node_id}/runtime/vm/resize` | POST /api/nodes/{node_id}/runtime/vm/resize |
| `POST` | `/api/nodes/{node_id}/ubuntu-pro/attach` | POST /api/nodes/{node_id}/ubuntu-pro/attach |
| `POST` | `/api/nodes/{node_id}/ubuntu-pro/detach` | POST /api/nodes/{node_id}/ubuntu-pro/detach |
| `POST` | `/api/nodes/{node_id}/ubuntu-pro/toggle-service` | POST /api/nodes/{node_id}/ubuntu-pro/toggle-service |
| `GET` | `/api/registry/images` | GET /api/registry/images |
| `GET` | `/api/registry/images/latest` | GET /api/registry/images/latest |
| `POST` | `/api/registry/images/prune` | POST /api/registry/images/prune |
| `POST` | `/api/registry/images/push` | POST /api/registry/images/push |
| `POST` | `/api/registry/images/report` | POST /api/registry/images/report |
| `POST` | `/api/steam/gslt/create` | POST /api/steam/gslt/create |
| `POST` | `/api/steam/gslt/delete` | POST /api/steam/gslt/delete |
| `GET` | `/api/steam/gslt/list` | GET /api/steam/gslt/list |
| `POST` | `/api/steam/gslt/memo` | POST /api/steam/gslt/memo |
| `POST` | `/api/steam/gslt/regenerate` | POST /api/steam/gslt/regenerate |
| `GET` | `/api/steam/workshop/collections` | GET /api/steam/workshop/collections |

## 6. Устранение неполадок

| Симптом / Ошибка | Решение |
| --- | --- |
| Экземпляр завис в статусе `reconciling` | Проверьте журналы `reinstall_worker` или `transfer_preparation_worker` (`journalctl -u novus-panel`) и каталог `<dirname(state)>/reinstall-receipts` на узле. |
| Перенос не запускается | Убедитесь, что все необходимые флаги `NOVUS_INSTANCE_TRANSFER_*_ENABLED` (панель) и `NOVUS_AGENT_INSTANCE_TRANSFER_*_ENABLED` (агент) явно установлены в `true` (по умолчанию `false`). |
| `agent_contract_unavailable` | Проверьте `systemctl status novus-agent`, расхождение NTP (`±15s`), CA для mTLS (`NOVUS_AGENT_GRPC_CLIENT_CA`) и выполните `novus-grpc-probe`. |
| 404 на `/api/matrices*` | Ожидаемое поведение в `0.12.1-dev` — UI/API редактора матриц отложен до v1.1 (намерение gRPC агента `matrix.deploy` остаётся активным). |

## 7. Известные особенности и ограничения

- Четырёхстороннее расхождение версий: `module.json` (`1.2.0`), `registry/index.json` (`1.0.0`), `modules/CHANGELOG.md` (`1.2.2`), `releases/services/1.2.0/` (подписанный файл `.sig.json` присутствует).
- Редактор матриц (`src/Frontend/Matrices/`) отложен до v1.1 и исключён из `AppShell.vue` и OpenAPI 3.1.
- В каталоге `src/Frontend/Services/components/components/` присутствуют дублирующиеся вложенные компоненты мастера, а устаревший PHP-код `src/Backend/Services/Runtime/` дублирует файлы VFS/Scheduler.

## 8. Связанные руководства

- `panel-core/docs/user/infrastructure-workflows.md`
- `panel-core/docs/operators/nodes-and-agent-updates.md`
- `agent-core/docs/PAIRING.md`
- `agent-core/docs/REFERENCE_RPC_AND_INTENTS.md`
