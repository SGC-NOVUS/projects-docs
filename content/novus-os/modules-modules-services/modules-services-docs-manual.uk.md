---
id: module-services-manual
cluster: novus-os
category: modules-modules-services
order: 40
status: active
version: 1.2.0
title: 'Сервіси, ігрові сервери Docker, вузли та мережеві канали — посібник користувача та оператора'
description: 'Права доступу, покрокові робочі процеси, змінні конфігурації та усунення несправностей для модуля services.'
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/services/docs/manual.md
managed_by: sync_private_docs
---
# Сервіси, ігрові сервери Docker, вузли та мережеві канали — посібник користувача та оператора

> **Статус:** Активний (Go Control-Plane · API `matrices` відкладено до v1.1) · **ID модуля:** `services` · **Версія:** `1.2.0`

## 1. Огляд

Базовий модуль оркестрації робочих навантажень, що керує ігровими серверами та сервісними застосунками Docker, спареними вузлами `novus-agent` (реєстрація, перевірка стану, життєвий цикл ОС, перевірка релізів GitHub і `UpdateAgent`), пулами та псевдонімами мережевих каналів, інтеграціями Steam GSLT/Workshop, підписаним реєстром модулів, перевстановленням зі збереженням даних (Preserving Reinstall), перенесенням між вузлами (типово вимкнено) та точками монтування сховищ. Примітка: **редактор матриць (Matrices Editor)** (`/matrices`, `/api/matrices*`) відкладено до v1.1.

## 2. Необхідні права доступу та зіставлення ролей

### Активні права середовища виконання Go (міграції `panel-core` `0014`, `0029`, `0042`)

- `platform.instances.read`
- `platform.instances.write`
- `platform.instances.admin`
- `platform.agents.read`
- `instance.{read,console,files.*,power.*,backups.*,settings.*,admin}`
- `platform.registry.{read,admin}` (`0029`, **прямі призначення ролям не засіяні**)

> **Примітка щодо початкового заповнення ролей:** У `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` успадковує `viewer` і **не отримує прямих додаткових прав**, доки адміністратор явно не призначить дозволи `platform.database.*`.

### Застарілі рядки, оголошені в `module.json`

- `platform.instances.read`
- `platform.instances.manage`
- `platform.nodes.read`
- `platform.nodes.manage`

Критичні операції зміни даних можуть повертати HTTP **`423 step_up_required`**, вимагаючи свіжої перевірки TOTP MFA перед повторною спробою.

## 3. Покроковий робочий процес оператора

1. **Спарювання вузла:** Виконайте `sudo novus-agent generate-pairing-token --ttl-minutes 15` на віддаленому вузлі, відкрийте **Інфраструктура -> Вузли -> Додати вузол**, введіть `node2.domain.com:9443` і токен, а потім переконайтеся, що статус змінився на `online`.
2. **Створення сервера або сервісу:** Відкрийте **Інфраструктура -> Dockers -> Сервери** (або **Сервіси**), виберіть вузол, образ, CPU, RAM і порти (`CheckPorts` / `AllocatePorts`) та виконайте розгортання.
3. **Керування живленням і розкладами:** Використовуйте дії «Запустити / Зупинити / Перезапустити / Примусово завершити» або налаштуйте автоматичні розклади (`instance_schedule_worker`).
4. **Оновлення агента:** Відкрийте картку вузла, натисніть **Перевірити оновлення** (`SGC-NOVUS/agent`), перевірте сумісність і натисніть **Оновити агента** (перевіряється SHA-256 і зберігається резервна копія `.bak` для відкату).
5. **Виділення мережевих каналів:** Керуйте багаторазовими пулами IP/портів, призначайте основні та резервні кінцеві точки й перемикайте їх без перезбирання контейнера.

## 4. Змінні середовища та параметри середовища виконання

- `NOVUS_AGENT_REINSTALL_EXECUTION_ENABLED` (`true`)
- `NOVUS_INSTANCE_TRANSFER_*_ENABLED` (`false`)
- `NOVUS_AGENT_INSTANCE_TRANSFER_*_ENABLED` (`false`)
- `NOVUS_LOCAL_AGENT_ID`
- `NOVUS_AGENT_TLS_CA`

## 5. Активні кінцеві точки Control-Plane (101 шлях)

Повні схеми запитів і відповідей, а також визначення компонентів наведено в [openapi.yaml](openapi.yaml).

| Метод(и) | Шлях | Опис |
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
| `GET`, `POST` | `/api/instances` | *(див. `openapi.yaml`)* |
| `GET` | `/api/instances/activity` | GET /api/instances/activity |
| `POST` | `/api/instances/adopt` | POST /api/instances/adopt |
| `POST` | `/api/instances/create` | Створення контейнера на вузлі агента |
| `POST` | `/api/instances/delete` | *(див. `openapi.yaml`)* |
| `GET` | `/api/instances/discovery` | *(див. `openapi.yaml`)* |
| `GET` | `/api/instances/jobs` | *(див. `openapi.yaml`)* |
| `GET` | `/api/instances/map-icon` | GET /api/instances/map-icon |
| `POST` | `/api/instances/map-icon/upload` | POST /api/instances/map-icon/upload |
| `GET` | `/api/instances/mounts` | GET /api/instances/mounts |
| `POST` | `/api/instances/power` | POST /api/instances/power |
| `GET` | `/api/instances/preview` | *(див. `openapi.yaml`)* |
| `GET` | `/api/instances/profile` | *(див. `openapi.yaml`)* |
| `POST` | `/api/instances/profile/dependencies` | *(див. `openapi.yaml`)* |
| `POST` | `/api/instances/profile/ports` | *(див. `openapi.yaml`)* |
| `POST` | `/api/instances/profile/resources` | *(див. `openapi.yaml`)* |
| `POST` | `/api/instances/profile/steam` | *(див. `openapi.yaml`)* |
| `POST` | `/api/instances/provision` | *(див. `openapi.yaml`)* |
| `GET` | `/api/instances/provision-log` | Читання записаних етапів створення контейнера |
| `POST` | `/api/instances/rebuild-image` | POST /api/instances/rebuild-image |
| `POST` | `/api/instances/reinstall` | Постановка в чергу заміни контейнера зі збереженням даних |
| `GET` | `/api/instances/reinstall/status` | Читання статусу перевстановлення зі збереженням даних |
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
| `POST` | `/api/instances/transfers/handoff` | Перемикання, відновлення або активація обмеженого перенесення екземпляра |
| `POST` | `/api/instances/transfers/initiate` | POST /api/instances/transfers/initiate |
| `POST` | `/api/instances/transfers/return` | Постановка в чергу повернення зупиненого екземпляра після завершеного перенесення |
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

## 6. Усунення несправностей

| Симптом / Помилка | Вирішення |
| --- | --- |
| Екземпляр завис у статусі `reconciling` | Перевірте журнали `reinstall_worker` або `transfer_preparation_worker` (`journalctl -u novus-panel`) та каталог `<dirname(state)>/reinstall-receipts` на вузлі. |
| Перенесення не запускається | Переконайтеся, що всі необхідні прапорці `NOVUS_INSTANCE_TRANSFER_*_ENABLED` (панель) і `NOVUS_AGENT_INSTANCE_TRANSFER_*_ENABLED` (агент) явно встановлено у `true` (типово `false`). |
| `agent_contract_unavailable` | Перевірте `systemctl status novus-agent`, розбіжність NTP (`±15s`), CA для mTLS (`NOVUS_AGENT_GRPC_CLIENT_CA`) та виконайте `novus-grpc-probe`. |
| 404 на `/api/matrices*` | Очікувана поведінка в `0.12.1-dev` — UI/API редактора матриць відкладено до v1.1 (намір gRPC агента `matrix.deploy` залишається активним). |

## 7. Відомі особливості та обмеження

- Чотиристороннє розходження версій: `module.json` (`1.2.0`), `registry/index.json` (`1.0.0`), `modules/CHANGELOG.md` (`1.2.2`), `releases/services/1.2.0/` (підписаний файл `.sig.json` наявний).
- Редактор матриць (`src/Frontend/Matrices/`) відкладено до v1.1 та вилучено з `AppShell.vue` й OpenAPI 3.1.
- У каталозі `src/Frontend/Services/components/components/` наявні дубльовані вкладені компоненти майстра, а застарілий PHP-код `src/Backend/Services/Runtime/` дублює файли VFS/Scheduler.

## 8. Пов’язані посібники

- `panel-core/docs/user/infrastructure-workflows.md`
- `panel-core/docs/operators/nodes-and-agent-updates.md`
- `agent-core/docs/PAIRING.md`
- `agent-core/docs/REFERENCE_RPC_AND_INTENTS.md`
