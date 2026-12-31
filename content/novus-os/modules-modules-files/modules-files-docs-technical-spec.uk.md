---
id: module-files-technical-spec
cluster: novus-os
category: modules-modules-files
order: 50
status: active
version: 1.1.0
title: "Файли та файловий менеджер VFS — технічна специфікація"
description: "Перевірений контракт маніфесту, належність Go-домену, повний перелік файлів, карта кінцевих точок OpenAPI 3.1 і статус підписів релізів для модуля files."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/files/docs/technical-spec.md
managed_by: sync_private_docs
---
# Файли та файловий менеджер VFS — технічна специфікація

## 1. Відповідність маніфесту та реєстру

| Поле | Значення |
| --- | --- |
| **ID / Slug** | `files` |
| **Версія (`module.json` на диску)** | `1.1.0` |
| **Версія (`registry/index.json`)** | `1.0.0` |
| **Категорія / Ядро** | `core` / `is_core=true` |
| **Режим виконання** | `plugin` |
| **Контракт платформи** | `panel-agent-api@1.0.0` |
| **Клас провайдера (застарілий маніфест)** | `Novus\Modules\Files\ServiceProvider` |
| **Сумісність (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(застаріле поле PHP — робоче середовище виконує Go `1.27`)* |
| **Доступний для встановлення під час налаштування** | `false`  |
| **Слот UI** | Бічне меню (`route: /files`, `icon: folder-tree`, `order: 8`, `label: sidebar.files`) |
| **Залежності** | Немає |
| **Артефакти релізу (`releases/files/`)** | `1.0.0` (tar.gz, sha256, sig.json); `1.1.0` (tar.gz, sha256, без sig) |

## 2. Належність до Go Control-Plane (`panel-core`)

- **Статус:** Активний (Go Control-Plane)
- **Go-домени:** `internal/domains/runtime` + `internal/domains/transport` (32 шляхи OpenAPI; окремого Go-пакета `files` немає)
- **Зріз OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **32 шляхи**, **32 операції**

## 3. Оголошені дозволи

- `platform.files.read`
- `platform.files.write`

## 4. Перевірений перелік вихідних файлів

### `src/Backend/` (9 файлів)

- `Modules/FilesVFS/Http/controllers.php`
- `Modules/FilesVFS/Providers/files_vfs_http.php`
- `Modules/FilesVFS/Providers/files_vfs_runtime.php`
- `Modules/FilesVFS/Routes/api_file_gateways.php`
- `Modules/FilesVFS/Routes/api_vfs_container.php`
- `Modules/FilesVFS/Services/runtime_services.php`
- `Services/LocalVfsAdapter.php`
- `Services/VfsService.php`
- `Services/VfsUploadTicketService.php`

### `src/Frontend/` (16 файлів)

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

### `database/` (0 файлів)

*(немає)*

### `tests/` (0 файлів)

*(немає)*

### `src/Agent/` (0 файлів)

*(немає)*

## 5. Матриця активних кінцевих точок OpenAPI 3.1

| Метод(и) | Шлях | Опис |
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

## 6. Примітки щодо перевірки та пакування

- Запускайте `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` із кореневого каталогу репозиторію `modules`.
- Архіви релізів мають містити `.tar.gz`, `.sha256` та `.sig.json` (RSA-SHA256), підписаний ідентифікатором ключа `sgc-novus-modules`, перед запуском суворої перевірки підписів (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Відомі застереження для цього модуля:

- В архіві релізу `releases/files/1.1.0/` відсутній файл `.sig.json`; у `registry/index.json` досі вказана версія `1.0.0`.
- Сервіс gRPC `NovusFileSystem` в `agent-core` реалізує лише `ReadFileStream` (1/6 RPC); активні файлові операції Go використовують `NovusRuntimeSurface.Vfs*`.
- Деякі застарілі PHP-сервіси продубльовані всередині `modules/services/src/Backend/Services/Runtime/`.
