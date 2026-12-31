---
id: module-services-technical-spec
cluster: novus-os
category: modules-modules-services
order: 50
status: active
version: 1.2.0
title: Сервисы, игровые серверы Docker, узлы и сетевые каналы — Техническая спецификация
description: Проверенный контракт манифеста, принадлежность доменам Go, полный перечень
  файлов, карта конечных точек OpenAPI 3.1 и статус подписей релизов для модуля services.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/services/docs/technical-spec.md
managed_by: sync_private_docs
---
# Сервисы, игровые серверы Docker, узлы и сетевые каналы — Техническая спецификация

## 1. Соответствие манифеста и реестра

| Поле | Значение |
| --- | --- |
| **ID / Slug** | `services` |
| **Версия (`module.json` на диске)** | `1.2.0` |
| **Версия (`registry/index.json`)** | `1.0.0` |
| **Категория / Core** | `infrastructure` / `is_core=false` |
| **Режим среды выполнения** | `plugin` |
| **Контракт платформы** | `panel-agent-api@1.0.0` |
| **Класс провайдера (устаревший манифест)** | `Novus\Modules\Services\ServiceProvider` |
| **Совместимость (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(устаревшее поле PHP — рабочая среда выполнения работает на Go `1.27`)* |
| **Установка при первоначальной настройке** | `true` (`docker`, `docker-compose`, `novus-agent`) |
| **Слот интерфейса** | Боковая панель (`route: /services`, `icon: server`, `order: 3`, `label: sidebar.services`) |
| **Зависимости** | `files` (>=1.0.0) |
| **Артефакты релизов (`releases/services/`)** | `1.0.0` (tar.gz, sha256, sig.json); `1.2.0` (tar.gz, sha256, sig.json) |

## 2. Принадлежность в Go Control-Plane (`panel-core`)

- **Статус:** Активен (Go control-plane · API `matrices` отложен до v1.1)
- **Домен(ы) Go:** `internal/domains/instances` (41 файл Go, 33 маршрута mux) + `internal/domains/networkchannels` (4 файла Go, 11 маршрутов mux) + `internal/domains/runtime` (`nodes`, `client/servers`, `registry`, `steam`, `mounts`, дополнительные маршруты `instances`)
- **Срез OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **101 путь**, **104 операции**

## 3. Объявленные разрешения

- `platform.instances.read`
- `platform.instances.manage`
- `platform.nodes.read`
- `platform.nodes.manage`

## 4. Проверенный перечень исходных файлов

### `src/Backend/` (87 файлов)

- `Controllers/InstancesController.php`
- `Modules/RuntimeInstances/Http/runtime_access_http.php`
- `Modules/RuntimeInstances/Http/runtime_network_sites_loader_http.php`
- `Modules/RuntimeInstances/Http/runtime_surface_http.php`
- `Modules/RuntimeInstances/Http/runtime_vfs_gitops_http.php`
- `Modules/RuntimeInstances/Providers/runtime_access_http.php`
- `Modules/RuntimeInstances/Providers/runtime_auxiliary_services.php`
- `Modules/RuntimeInstances/Providers/runtime_core.php`
- `Modules/RuntimeInstances/Providers/runtime_management_services.php`
- `Modules/RuntimeInstances/Providers/runtime_network_channels.php`
- `Modules/RuntimeInstances/Providers/runtime_network_sites_loader.php`
- `Modules/RuntimeInstances/Providers/runtime_surface_http.php`
- `Modules/RuntimeInstances/Providers/runtime_vfs_gitops.php`
- `Modules/RuntimeInstances/Routes/api_client_servers.php`
- `Modules/RuntimeInstances/Routes/api_filegateways_network_channels.php`
- `Modules/RuntimeInstances/Routes/api_instances_activity.php`
- `Modules/RuntimeInstances/Routes/api_instances_core.php`
- `Modules/RuntimeInstances/Routes/api_registry.php`
- `Modules/RuntimeInstances/Routes/api_steam_integrations.php`
- `Modules/RuntimeInstances/Services/runtime_access_services.php`
- `Modules/RuntimeInstances/Services/runtime_auxiliary_services.php`
- `Modules/RuntimeInstances/Services/runtime_core_services.php`
- `Modules/RuntimeInstances/Services/runtime_management_services.php`
- `Modules/RuntimeInstances/Services/runtime_network_channels_services.php`
- `Modules/RuntimeInstances/Services/runtime_network_sites_loader_services.php`
- `Modules/RuntimeInstances/Services/runtime_surface_services.php`
- `Modules/RuntimeInstances/Services/runtime_vfs_gitops_services.php`
- `Routes/api_agent_transport_federation.php`
- `Routes/api_nodes.php`
- `Services/Infrastructure/ConnectionService.php`
- *... и ещё 57 файлов*

### `src/Frontend/` (156 файлов)

- `Components/SettingsNodesTab.vue`
- `Components/SettingsResourcePoolsTab.vue`
- `Matrices/routes.ts`
- `Matrices/style.css`
- `Matrices/views/MatricesIndex.vue`
- `Nodes/routes.ts`
- `Nodes/style.css`
- `Nodes/components/NodeNetworkQuotaModal.vue`
- `Nodes/components/OsLifecycleModal.vue`
- `Nodes/stores/nodesStore.ts`
- `Nodes/views/NodesIndex.vue`
- `Services/routes.ts`
- `Services/components/FileGatewaysManager.vue`
- `Services/components/InstanceActionsTab.vue`
- `Services/components/InstanceBackups.vue`
- `Services/components/InstanceConsole.vue`
- `Services/components/InstanceDatabases.vue`
- `Services/components/InstanceDeleteModal.vue`
- `Services/components/InstanceDetailDrawer.vue`
- `Services/components/InstanceDetailHeader.vue`
- `Services/components/InstanceDetailTabsShell.vue`
- `Services/components/InstanceFiles.vue`
- `Services/components/InstanceGameRuntimeWidget.vue`
- `Services/components/InstanceGatewaysTab.vue`
- `Services/components/InstanceLifecycleManager.vue`
- `Services/components/InstanceNetworkManager.vue`
- `Services/components/InstanceNetworkTab.vue`
- `Services/components/InstancePlayersModal.vue`
- `Services/components/InstanceSchedules.vue`
- `Services/components/InstanceSettingsEditor.vue`
- *... и ещё 126 файлов*

### `database/` (4 файла)

- `migrations/0005_novus_os_instance_profile_surface_pg18.sql`
- `migrations/0006_novus_os_panel_nodes_runtime_surface_pg18.sql`
- `migrations/0007_novus_os_panel_matrices_runtime_surface_pg18.sql`
- `migrations/0010_novus_os_node_allocations_runtime_surface_pg18.sql`

### `tests/` (0 файлов)

*(нет)*

### `src/Agent/` (0 файлов)

*(нет)*

## 5. Матрица активных конечных точек OpenAPI 3.1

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
| `POST` | `/api/instances/create` | Создать контейнер на узле агента |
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
| `GET` | `/api/instances/provision-log` | Прочитать записанные этапы создания контейнера |
| `POST` | `/api/instances/rebuild-image` | POST /api/instances/rebuild-image |
| `POST` | `/api/instances/reinstall` | Поставить в очередь сохраняющую замену контейнера (Preserving Reinstall) |
| `GET` | `/api/instances/reinstall/status` | Прочитать статус Preserving Reinstall |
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
| `POST` | `/api/instances/transfers/handoff` | Переключить, восстановить или активировать ограниченный перенос экземпляра |
| `POST` | `/api/instances/transfers/initiate` | POST /api/instances/transfers/initiate |
| `POST` | `/api/instances/transfers/return` | Поставить в очередь возврат остановленного экземпляра после завершённого переноса |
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

## 6. Примечания по валидации и упаковке

- Запустите `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` из корня репозитория `modules`.
- Архивы релизов требуют наличия файлов `.tar.gz`, `.sha256` и `.sig.json` с подписью RSA-SHA256 (идентификатор ключа `sgc-novus-modules`) перед выполнением строгой проверки подписей (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Известные ограничения и особенности данного модуля:

- Четырёхстороннее расхождение версий: `module.json` (`1.2.0`), `registry/index.json` (`1.0.0`), `modules/CHANGELOG.md` (`1.2.2`), `releases/services/1.2.0/` (присутствует подписанный `.sig.json`).
- Редактор матриц (`src/Frontend/Matrices/`) отложен до v1.1 и исключён из `AppShell.vue` и OpenAPI 3.1.
- В `src/Frontend/Services/components/components/` присутствуют дублирующиеся вложенные компоненты мастера, а устаревшие PHP-файлы `src/Backend/Services/Runtime/` дублируют файлы VFS и планировщика.
