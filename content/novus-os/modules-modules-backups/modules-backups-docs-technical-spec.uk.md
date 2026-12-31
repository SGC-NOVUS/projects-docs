---
id: module-backups-technical-spec
cluster: novus-os
category: modules-modules-backups
order: 50
status: active
version: 1.1.0
title: Резервне копіювання, знімки та Restore Drill — технічна специфікація
description: Перевірений контракт маніфесту, належність домену Go, повний перелік
  файлів, карта кінцевих точок OpenAPI 3.1 та статус підпису релізів для модуля backups.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/backups/docs/technical-spec.md
managed_by: sync_private_docs
---
# Резервне копіювання, знімки та Restore Drill — технічна специфікація

## 1. Паритет маніфесту та реєстру

| Поле | Значення |
| --- | --- |
| **ID / Slug** | `backups` |
| **Версія (`module.json` на диску)** | `1.1.0` |
| **Версія (`registry/index.json`)** | `1.0.0` |
| **Категорія / Ядро** | `core` / `is_core=true` |
| **Режим виконання** | `plugin` |
| **Контракт платформи** | `panel-agent-api@1.0.0` |
| **Клас провайдера (застарілий маніфест)** | `Novus\Modules\Backups\ServiceProvider` |
| **Сумісність (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(застаріле поле PHP — актуальне середовище виконання: Go `1.27`)* |
| **Встановлюється під час первинного запуску** | `false` |
| **Слот інтерфейсу** | Бічна панель (`route: /backups`, `icon: archive`, `order: 9`, `label: sidebar.backups`) |
| **Залежності** | `files` (>=1.0.0) |
| **Артефакти релізу (`releases/backups/`)** | `1.0.0` (tar.gz, sha256, sig.json); `1.1.0` (tar.gz, sha256, NO-sig) |

## 2. Належність у Go Control-Plane (`panel-core`)

- **Статус:** Активний (Go Control-Plane)
- **Домен(и) Go:** `internal/domains/backups` (18 файлів Go, 33 маршрути mux) + `internal/domains/runtime` (`GET /api/backups/storages`)
- **Зріз OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **34 шляхи**, **36 операцій**

## 3. Оголошені дозволи

- `platform.backups.read`
- `platform.backups.manage`

## 4. Перевірений склад вихідних файлів

### `src/Backend/` (9 файлів)

- `Controllers/BackupsController.php`
- `Routes/api_backups.php`
- `Services/Backups/AgentBackupService.php`
- `Services/Backups/BackupPlanService.php`
- `Services/Backups/BackupRuntimeService.php`
- `Services/Backups/BackupsService.php`
- `Services/Backups/DriveUploader.php`
- `Services/Backups/InstanceBackupEnhancementService.php`
- `Services/Backups/SudoBackups.php`

### `src/Frontend/` (4 файли)

- `Backups/routes.ts`
- `Backups/style.css`
- `Backups/views/BackupsIndex.vue`
- `Backups/views/GoRestoreDrill.vue`

### `database/` (0 файлів)

*(відсутні)*

### `tests/` (0 файлів)

*(відсутні)*

### `src/Agent/` (0 файлів)

*(відсутні)*

## 5. Матриця активних кінцевих точок OpenAPI 3.1

| Метод(и) | Шлях | Опис |
| --- | --- | --- |
| `GET` | `/api/backup-plans` | GET /api/backup-plans |
| `POST` | `/api/backup-plans/create` | POST /api/backup-plans/create |
| `POST` | `/api/backup-plans/delete` | POST /api/backup-plans/delete |
| `GET` | `/api/backup-plans/get` | GET /api/backup-plans/get |
| `POST` | `/api/backup-plans/run` | POST /api/backup-plans/run |
| `POST` | `/api/backup-plans/run/queue` | POST /api/backup-plans/run/queue |
| `POST` | `/api/backup-plans/update` | POST /api/backup-plans/update |
| `GET` | `/api/backups` | GET /api/backups |
| `POST` | `/api/backups/artifacts/{artifact_id}/restore-drill` | Перевірка каталогізованого архіву ZK2 в ізольованому робочому просторі |
| `POST`, `GET` | `/api/backups/artifacts/{artifact_id}/webroot-copy` | Відновлення файлів вебсайту в окремий локальний каталог вузла |
| `POST` | `/api/backups/db` | POST /api/backups/db |
| `POST` | `/api/backups/db/queue` | POST /api/backups/db/queue |
| `POST` | `/api/backups/delete` | POST /api/backups/delete |
| `GET` | `/api/backups/delivery-runs` | Список останніх постійних запусків резервного копіювання |
| `POST` | `/api/backups/dispatch` | POST /api/backups/dispatch |
| `GET` | `/api/backups/download` | GET /api/backups/download |
| `GET`, `POST` | `/api/backups/instance` | GET /api/backups/instance |
| `GET` | `/api/backups/instance/download-url` | GET /api/backups/instance/download-url |
| `POST` | `/api/backups/instance/lock` | POST /api/backups/instance/lock |
| `POST` | `/api/backups/instance/restore` | POST /api/backups/instance/restore |
| `POST` | `/api/backups/instance/unlock` | POST /api/backups/instance/unlock |
| `GET` | `/api/backups/restore-drills/{operation_id}` | Читання операції перевірки ZK2 |
| `POST` | `/api/backups/restore/db` | POST /api/backups/restore/db |
| `POST` | `/api/backups/restore/site` | POST /api/backups/restore/site |
| `POST` | `/api/backups/site` | POST /api/backups/site |
| `POST` | `/api/backups/site/queue` | POST /api/backups/site/queue |
| `GET` | `/api/backups/storages` | GET /api/backups/storages |
| `POST` | `/api/backups/storages/clean` | POST /api/backups/storages/clean |
| `POST` | `/api/backups/storages/create` | POST /api/backups/storages/create |
| `POST` | `/api/backups/storages/delete` | POST /api/backups/storages/delete |
| `POST` | `/api/backups/storages/oauth-init` | POST /api/backups/storages/oauth-init |
| `POST` | `/api/backups/storages/probe` | POST /api/backups/storages/probe |
| `POST` | `/api/backups/storages/ssh-keygen` | POST /api/backups/storages/ssh-keygen |
| `POST` | `/api/backups/storages/update` | POST /api/backups/storages/update |

## 6. Примітки щодо перевірки та пакування

- Запустіть `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` із кореня репозиторію `modules`.
- Архіви релізів вимагають наявності файлів `.tar.gz`, `.sha256` та `.sig.json` із підписом RSA-SHA256 та ідентифікатором ключа `sgc-novus-modules` перед запуском суворої перевірки підписів (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Відомі обмеження для цього модуля:

- В архіві релізу `releases/backups/1.1.0/` відсутній файл підпису `.sig.json`; виконайте повторне підписання перед увімкненням `MODULES_REQUIRE_PLUGIN_SIGNATURES=1`.
- `registry/index.json` усе ще вказує версію `1.0.0`, тоді як у `module.json` на диску вказана `1.1.0`.
- Застарілі PHP-файли в `src/Backend/` замінено реалізацією `panel-core/core-go/internal/domains/backups`.
