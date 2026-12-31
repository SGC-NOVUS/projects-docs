---
id: module-backups-technical-spec
cluster: novus-os
category: modules-modules-backups
order: 50
status: active
version: 1.1.0
title: Резервное копирование, снимки и Restore Drill — техническая спецификация
description: Проверенный контракт манифеста, принадлежность домена Go, полный перечень
  файлов, карта конечных точек OpenAPI 3.1 и статус подписи релизов для модуля backups.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/backups/docs/technical-spec.md
managed_by: sync_private_docs
---
# Резервное копирование, снимки и Restore Drill — техническая спецификация

## 1. Паритет манифеста и реестра

| Поле | Значение |
| --- | --- |
| **ID / Slug** | `backups` |
| **Версия (`module.json` на диске)** | `1.1.0` |
| **Версия (`registry/index.json`)** | `1.0.0` |
| **Категория / Ядро** | `core` / `is_core=true` |
| **Режим выполнения** | `plugin` |
| **Контракт платформы** | `panel-agent-api@1.0.0` |
| **Класс провайдера (устаревший манифест)** | `Novus\Modules\Backups\ServiceProvider` |
| **Совместимость (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(устаревшее поле PHP — актуальная среда выполнения: Go `1.27`)* |
| **Устанавливается при первичном запуске** | `false` |
| **Слот интерфейса** | Боковая панель (`route: /backups`, `icon: archive`, `order: 9`, `label: sidebar.backups`) |
| **Зависимости** | `files` (>=1.0.0) |
| **Артефакты релиза (`releases/backups/`)** | `1.0.0` (tar.gz, sha256, sig.json); `1.1.0` (tar.gz, sha256, NO-sig) |

## 2. Принадлежность в Go Control-Plane (`panel-core`)

- **Статус:** Активен (Go Control-Plane)
- **Домен(ы) Go:** `internal/domains/backups` (18 файлов Go, 33 маршрута mux) + `internal/domains/runtime` (`GET /api/backups/storages`)
- **Срез OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **34 пути**, **36 операций**

## 3. Объявленные разрешения

- `platform.backups.read`
- `platform.backups.manage`

## 4. Проверенный состав исходных файлов

### `src/Backend/` (9 файлов)

- `Controllers/BackupsController.php`
- `Routes/api_backups.php`
- `Services/Backups/AgentBackupService.php`
- `Services/Backups/BackupPlanService.php`
- `Services/Backups/BackupRuntimeService.php`
- `Services/Backups/BackupsService.php`
- `Services/Backups/DriveUploader.php`
- `Services/Backups/InstanceBackupEnhancementService.php`
- `Services/Backups/SudoBackups.php`

### `src/Frontend/` (4 файла)

- `Backups/routes.ts`
- `Backups/style.css`
- `Backups/views/BackupsIndex.vue`
- `Backups/views/GoRestoreDrill.vue`

### `database/` (0 файлов)

*(отсутствуют)*

### `tests/` (0 файлов)

*(отсутствуют)*

### `src/Agent/` (0 файлов)

*(отсутствуют)*

## 5. Матрица активных конечных точек OpenAPI 3.1

| Метод(ы) | Путь | Описание |
| --- | --- | --- |
| `GET` | `/api/backup-plans` | GET /api/backup-plans |
| `POST` | `/api/backup-plans/create` | POST /api/backup-plans/create |
| `POST` | `/api/backup-plans/delete` | POST /api/backup-plans/delete |
| `GET` | `/api/backup-plans/get` | GET /api/backup-plans/get |
| `POST` | `/api/backup-plans/run` | POST /api/backup-plans/run |
| `POST` | `/api/backup-plans/run/queue` | POST /api/backup-plans/run/queue |
| `POST` | `/api/backup-plans/update` | POST /api/backup-plans/update |
| `GET` | `/api/backups` | GET /api/backups |
| `POST` | `/api/backups/artifacts/{artifact_id}/restore-drill` | Проверка каталогизированного архива ZK2 в изолированном рабочем пространстве |
| `POST`, `GET` | `/api/backups/artifacts/{artifact_id}/webroot-copy` | Восстановление файлов веб-сайта в отдельный локальный каталог узла |
| `POST` | `/api/backups/db` | POST /api/backups/db |
| `POST` | `/api/backups/db/queue` | POST /api/backups/db/queue |
| `POST` | `/api/backups/delete` | POST /api/backups/delete |
| `GET` | `/api/backups/delivery-runs` | Список последних постоянных запусков резервного копирования |
| `POST` | `/api/backups/dispatch` | POST /api/backups/dispatch |
| `GET` | `/api/backups/download` | GET /api/backups/download |
| `GET`, `POST` | `/api/backups/instance` | GET /api/backups/instance |
| `GET` | `/api/backups/instance/download-url` | GET /api/backups/instance/download-url |
| `POST` | `/api/backups/instance/lock` | POST /api/backups/instance/lock |
| `POST` | `/api/backups/instance/restore` | POST /api/backups/instance/restore |
| `POST` | `/api/backups/instance/unlock` | POST /api/backups/instance/unlock |
| `GET` | `/api/backups/restore-drills/{operation_id}` | Чтение операции проверки ZK2 |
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

## 6. Примечания по проверке и упаковке

- Запустите `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` из корня репозитория `modules`.
- Архивы релизов требуют наличия файлов `.tar.gz`, `.sha256` и `.sig.json` с подписью RSA-SHA256 и идентификатором ключа `sgc-novus-modules` перед запуском строгой проверки подписей (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Известные ограничения для этого модуля:

- В архиве релиза `releases/backups/1.1.0/` отсутствует файл подписи `.sig.json`; выполните повторное подписание перед включением `MODULES_REQUIRE_PLUGIN_SIGNATURES=1`.
- `registry/index.json` по-прежнему указывает версию `1.0.0`, тогда как в `module.json` на диске указана `1.1.0`.
- Устаревшие PHP-файлы в `src/Backend/` заменены реализацией `panel-core/core-go/internal/domains/backups`.
