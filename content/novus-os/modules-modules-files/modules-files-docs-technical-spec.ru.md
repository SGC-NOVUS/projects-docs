---
id: module-files-technical-spec
cluster: novus-os
category: modules-modules-files
order: 50
status: active
version: 1.1.0
title: "Файлы и файловый менеджер VFS — техническая спецификация"
description: "Проверенный контракт манифеста, принадлежность Go-домена, полный перечень файлов, карта конечных точек OpenAPI 3.1 и статус подписей релизов для модуля files."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/files/docs/technical-spec.md
managed_by: sync_private_docs
---
# Файлы и файловый менеджер VFS — техническая спецификация

## 1. Соответствие манифеста и реестра

| Поле | Значение |
| --- | --- |
| **ID / Slug** | `files` |
| **Версия (`module.json` на диске)** | `1.1.0` |
| **Версия (`registry/index.json`)** | `1.0.0` |
| **Категория / Ядро** | `core` / `is_core=true` |
| **Режим выполнения** | `plugin` |
| **Контракт платформы** | `panel-agent-api@1.0.0` |
| **Класс провайдера (устаревший манифест)** | `Novus\Modules\Files\ServiceProvider` |
| **Совместимость (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(устаревшее поле PHP — рабочая среда выполняет Go `1.27`)* |
| **Доступен к установке при настройке** | `false`  |
| **Слот UI** | Боковое меню (`route: /files`, `icon: folder-tree`, `order: 8`, `label: sidebar.files`) |
| **Зависимости** | Нет |
| **Артефакты релиза (`releases/files/`)** | `1.0.0` (tar.gz, sha256, sig.json); `1.1.0` (tar.gz, sha256, без sig) |

## 2. Принадлежность к Go Control-Plane (`panel-core`)

- **Статус:** Активен (Go Control-Plane)
- **Go-домены:** `internal/domains/runtime` + `internal/domains/transport` (32 пути OpenAPI; отдельного Go-пакета `files` нет)
- **Срез OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **32 пути**, **32 операции**

## 3. Объявленные разрешения

- `platform.files.read`
- `platform.files.write`

## 4. Проверенный перечень исходных файлов

### `src/Backend/` (9 файлов)

- `Modules/FilesVFS/Http/controllers.php`
- `Modules/FilesVFS/Providers/files_vfs_http.php`
- `Modules/FilesVFS/Providers/files_vfs_runtime.php`
- `Modules/FilesVFS/Routes/api_file_gateways.php`
- `Modules/FilesVFS/Routes/api_vfs_container.php`
- `Modules/FilesVFS/Services/runtime_services.php`
- `Services/LocalVfsAdapter.php`
- `Services/VfsService.php`
- `Services/VfsUploadTicketService.php`

### `src/Frontend/` (16 файлов)

- `Files/routes.ts`
- `Files/style.css`
- `Files/components/CloudVfsExplorerSection.vue`
- `Files/components/CodeEditorModal.vue`
- `Files/components/FileBrowserWindow.vue`
- `Files/components/FileContextMenu.vue`
- `Files/components/MonacoEditor.vue`
- `Files/components/useFileAgent.js`
- `Files/components/useFileNavigation.js`
- `Files/components/useFileOperations.js`
- `Files/components/useFileUpload.js`
- `Files/components/useFilesContext.js`
- `Files/components/useVfsClient.js`
- `Files/services/vfsUploadService.ts`
- `Files/views/FileManagerFeatureModule.vue`
- `Files/views/FilesIndex.vue`

### `database/` (0 файлов)

*(нет)*

### `tests/` (0 файлов)

*(нет)*

### `src/Agent/` (0 файлов)

*(нет)*

## 5. Матрица активных конечных точек OpenAPI 3.1

| Метод(ы) | Путь | Описание |
| --- | --- | --- |
| `POST` | `/api/container-fs/delete` | POST /api/container-fs/delete |
| `GET` | `/api/container-fs/list` | GET /api/container-fs/list |
| `POST` | `/api/container-fs/mkdir` | POST /api/container-fs/mkdir |
| `GET` | `/api/container-fs/read` | GET /api/container-fs/read |
| `POST` | `/api/container-fs/rename` | POST /api/container-fs/rename |
| `POST` | `/api/container-fs/write` | POST /api/container-fs/write |
| `POST` | `/api/file-gateways/fix-permissions` | POST /api/file-gateways/fix-permissions |
| `GET` | `/api/file-gateways/list` | GET /api/file-gateways/list |
| `GET` | `/api/file-gateways/options` | GET /api/file-gateways/options |
| `POST` | `/api/file-gateways/save` | POST /api/file-gateways/save |
| `POST` | `/api/vfs/chmod` | POST /api/vfs/chmod |
| `POST` | `/api/vfs/cloud/delete` | POST /api/vfs/cloud/delete |
| `GET` | `/api/vfs/cloud/list` | GET /api/vfs/cloud/list |
| `POST` | `/api/vfs/cloud/mkdir` | POST /api/vfs/cloud/mkdir |
| `POST` | `/api/vfs/cloud/sha256` | POST /api/vfs/cloud/sha256 |
| `GET` | `/api/vfs/cloud/storages` | GET /api/vfs/cloud/storages |
| `GET` | `/api/vfs/cloud/stream` | GET /api/vfs/cloud/stream |
| `POST` | `/api/vfs/compress` | POST /api/vfs/compress |
| `POST` | `/api/vfs/copy` | POST /api/vfs/copy |
| `POST` | `/api/vfs/delete` | POST /api/vfs/delete |
| `GET` | `/api/vfs/download` | GET /api/vfs/download |
| `POST` | `/api/vfs/extract` | POST /api/vfs/extract |
| `GET` | `/api/vfs/list` | GET /api/vfs/list |
| `POST` | `/api/vfs/mkdir` | POST /api/vfs/mkdir |
| `POST` | `/api/vfs/move` | POST /api/vfs/move |
| `GET` | `/api/vfs/read` | GET /api/vfs/read |
| `GET` | `/api/vfs/stat` | GET /api/vfs/stat |
| `POST` | `/api/vfs/upload-ticket` | POST /api/vfs/upload-ticket |
| `POST` | `/api/vfs/upload/chunk` | POST /api/vfs/upload/chunk |
| `POST` | `/api/vfs/upload/finalize` | POST /api/vfs/upload/finalize |
| `POST` | `/api/vfs/upload/init` | POST /api/vfs/upload/init |
| `POST` | `/api/vfs/write` | POST /api/vfs/write |

## 6. Примечания по проверке и упаковке

- Запускайте `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` из корневого каталога репозитория `modules`.
- Архивы релизов должны включать `.tar.gz`, `.sha256` и `.sig.json` (RSA-SHA256), подписанный идентификатором ключа `sgc-novus-modules`, перед запуском строгой проверки подписей (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Известные оговорки для этого модуля:

- В архиве релиза `releases/files/1.1.0/` отсутствует файл `.sig.json`; в `registry/index.json` по-прежнему указана версия `1.0.0`.
- Сервис gRPC `NovusFileSystem` в `agent-core` реализует только `ReadFileStream` (1/6 RPC); активные файловые операции Go используют `NovusRuntimeSurface.Vfs*`.
- Некоторые устаревшие PHP-сервисы продублированы внутри `modules/services/src/Backend/Services/Runtime/`.
