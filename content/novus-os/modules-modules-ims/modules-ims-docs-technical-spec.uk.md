---
id: module-ims-technical-spec
cluster: novus-os
category: modules-modules-ims
order: 50
status: active
version: 1.0.0
title: "IMS (система керування інцидентами) — технічна специфікація"
description: "Підтверджений контракт маніфесту, належність Go-домену, повний перелік файлів, мапа ендпоінтів OpenAPI 3.1 і статус підпису релізу для модуля ims."
last_updated: '2026-12-31'
source_locale: en
locale: uk
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/ims/docs/technical-spec.md
managed_by: sync_private_docs
translation_status: translated
---
# IMS (система керування інцидентами) — технічна специфікація

## 1. Відповідність маніфесту та реєстру

| Поле | Значення |
| --- | --- |
| **ID / Slug** | `ims` |
| **Версія (`module.json` на диску)** | `1.0.0` |
| **Версія (`registry/index.json`)** | `1.0.0` |
| **Категорія / Ядро** | `operations` / `is_core=false` |
| **Режим середовища виконання** | `plugin` |
| **Контракт платформи** | `panel-agent-api@1.0.0` |
| **Клас провайдера (застарілий маніфест)** | `Novus\Modules\Ims\ServiceProvider` |
| **Сумісність (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(застаріле поле PHP — робоче середовище виконання Go `1.27`)* |
| **Доступний для встановлення під час налаштування** | `false` |
| **Слот UI** | Бічне меню (`route: /ims`, `icon: alert-triangle`, `order: 1`, `label: sidebar.ims`) *(застаріле значення в реєстрі: `order: 2`)* |
| **Залежності** | `novus-id` (>=1.0.0) |
| **Артефакти релізу (`releases/ims/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Належність Control-Plane Go (`panel-core`)

- **Статус:** Активний (Control-Plane Go)
- **Go-домен(и):** `internal/domains/ims` (6 Go-файлів, 11 маршрутів mux)
- **Зріз OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **11 шляхів**, **11 операцій**

## 3. Оголошені дозволи

- `platform.ims.read`
- `platform.ims.manage`

## 4. Перевірений перелік вихідних файлів

### `src/Backend/` (6 файлів)

- `Controllers/IncidentsController.php`
- `Http/ims_controllers.php`
- `Providers/platform_ims.php`
- `Routes/api_ims.php`
- `Services/ims_services.php`
- `Services/Ims/IncidentService.php`

### `src/Frontend/` (3 файли)

- `Ims/routes.ts`
- `Ims/style.css`
- `Ims/views/ImsIndex.vue`

### `database/` (1 файл)

- `migrations/0013_novus_sd_setup_surfaces_pg18.sql`

### `tests/` (0 файлів)

*(немає)*

### `src/Agent/` (0 файлів)

*(немає)*

## 5. Матриця активних ендпоінтів OpenAPI 3.1

| Метод(и) | Шлях | Опис |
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

## 6. Примітки щодо валідації та пакування

- Запустіть `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` із кореня репозиторію `modules`.
- Архіви релізу потребують файлів `.tar.gz`, `.sha256` і підпису RSA-SHA256 `.sig.json`, підписаного ключем з ID `sgc-novus-modules`, перед запуском суворої перевірки підписів (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Відомі обмеження цього модуля:

- `registry/index.json` містить застаріле значення для `slots.sidebar.order` (`2` у реєстрі проти `1` на диску).
- Застарілі файли PHP у `src/Backend/` замінено реалізацією `core-go/internal/domains/ims`.
