---
id: module-ims-technical-spec
cluster: novus-os
category: modules-modules-ims
order: 50
status: active
version: 1.0.0
title: "IMS (система управления инцидентами) — техническая спецификация"
description: "Подтверждённый контракт манифеста, принадлежность Go-домена, полный перечень файлов, карта эндпоинтов OpenAPI 3.1 и статус подписи релиза для модуля ims."
last_updated: '2026-12-31'
source_locale: en
locale: ru
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/ims/docs/technical-spec.md
managed_by: sync_private_docs
translation_status: translated
---
# IMS (система управления инцидентами) — техническая спецификация

## 1. Соответствие манифеста и реестра

| Поле | Значение |
| --- | --- |
| **ID / Slug** | `ims` |
| **Версия (`module.json` на диске)** | `1.0.0` |
| **Версия (`registry/index.json`)** | `1.0.0` |
| **Категория / Ядро** | `operations` / `is_core=false` |
| **Режим среды выполнения** | `plugin` |
| **Контракт платформы** | `panel-agent-api@1.0.0` |
| **Класс провайдера (устаревший манифест)** | `Novus\Modules\Ims\ServiceProvider` |
| **Совместимость (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(устаревшее поле PHP — рабочая среда выполнения Go `1.27`)* |
| **Доступен для установки при настройке** | `false` |
| **Слот UI** | Боковое меню (`route: /ims`, `icon: alert-triangle`, `order: 1`, `label: sidebar.ims`) *(устаревшее значение в реестре: `order: 2`)* |
| **Зависимости** | `novus-id` (>=1.0.0) |
| **Артефакты релиза (`releases/ims/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Принадлежность Control-Plane Go (`panel-core`)

- **Статус:** Активен (Control-Plane Go)
- **Go-домен(ы):** `internal/domains/ims` (6 Go-файлов, 11 маршрутов mux)
- **Срез OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **11 путей**, **11 операций**

## 3. Объявленные разрешения

- `platform.ims.read`
- `platform.ims.manage`

## 4. Проверенный перечень исходных файлов

### `src/Backend/` (6 файлов)

- `Controllers/IncidentsController.php`
- `Http/ims_controllers.php`
- `Providers/platform_ims.php`
- `Routes/api_ims.php`
- `Services/ims_services.php`
- `Services/Ims/IncidentService.php`

### `src/Frontend/` (3 файла)

- `Ims/routes.ts`
- `Ims/style.css`
- `Ims/views/ImsIndex.vue`

### `database/` (1 файл)

- `migrations/0013_novus_sd_setup_surfaces_pg18.sql`

### `tests/` (0 файлов)

*(нет)*

### `src/Agent/` (0 файлов)

*(нет)*

## 5. Матрица активных эндпоинтов OpenAPI 3.1

| Метод(ы) | Путь | Описание |
| --- | --- | --- |
| `GET` | `/api/ims/incidents` | GET /api/ims/incidents |
| `POST` | `/api/ims/incidents/close` | POST /api/ims/incidents/close |
| `POST` | `/api/ims/incidents/create` | POST /api/ims/incidents/create |
| `POST` | `/api/ims/incidents/delete` | POST /api/ims/incidents/delete |
| `GET` | `/api/ims/incidents/get` | GET /api/ims/incidents/get |
| `POST` | `/api/ims/incidents/update` | POST /api/ims/incidents/update |
| `POST` | `/api/ims/incidents/validate` | POST /api/ims/incidents/validate |
| `POST` | `/api/ims/service-desk/archive` | POST /api/ims/service-desk/archive |
| `GET` | `/api/ims/sla/preview` | GET /api/ims/sla/preview |
| `GET` | `/api/ims/stats` | GET /api/ims/stats |
| `POST` | `/api/ims/telegram/test` | POST /api/ims/telegram/test |

## 6. Примечания по валидации и упаковке

- Запустите `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` из корня репозитория `modules`.
- Архивы релиза требуют файлов `.tar.gz`, `.sha256` и подписи RSA-SHA256 `.sig.json`, подписанной ключом с ID `sgc-novus-modules`, перед запуском строгой проверки подписей (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Известные ограничения этого модуля:

- `registry/index.json` содержит устаревшее значение для `slots.sidebar.order` (`2` в реестре против `1` на диске).
- Устаревшие файлы PHP в `src/Backend/` заменены реализацией `core-go/internal/domains/ims`.
