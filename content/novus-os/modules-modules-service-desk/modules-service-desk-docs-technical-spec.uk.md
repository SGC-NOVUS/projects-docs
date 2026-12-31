---
id: module-service-desk-technical-spec
cluster: novus-os
category: modules-modules-service-desk
order: 50
status: stub
version: 1.0.0
title: Service Desk (підтримка користувачів і тікети) — технічна специфікація
description: Перевірений контракт маніфесту, належність домену Go, повний перелік
  файлів, карта кінцевих точок OpenAPI 3.1 та статус підпису релізів для модуля service-desk.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/service-desk/docs/technical-spec.md
managed_by: sync_private_docs
---
# Service Desk (підтримка користувачів і тікети) — технічна специфікація

## 1. Паритет маніфесту та реєстру

| Поле | Значення |
| --- | --- |
| **ID / Slug** | `service-desk` |
| **Версія (`module.json` на диску)** | `1.0.0` |
| **Версія (`registry/index.json`)** | `1.0.0` |
| **Категорія / Ядро** | `operations` / `is_core=false` |
| **Режим виконання** | `plugin` |
| **Контракт платформи** | `panel-agent-api@1.0.0` |
| **Клас провайдера (застарілий маніфест)** | `Novus\Modules\ServiceDesk\ServiceProvider` |
| **Сумісність (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(застаріле поле PHP — актуальне середовище виконання: Go `1.27`)* |
| **Встановлюється під час первинного запуску** | `false` |
| **Слот інтерфейсу** | Бічна панель (`route: /support`, `icon: life-buoy`, `order: 17`, `label: sidebar.service_desk`) *(у реєстрі застаріло: `order: 1`)* |
| **Залежності** | `novus-id` (>=1.0.0) |
| **Артефакти релізу (`releases/service-desk/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Належність у Go Control-Plane (`panel-core`)

- **Статус:** Заглушка (без інтерфейсу, без маршрутів)
- **Домен(и) Go:** Немає — усередині `internal/domains/ims` існує лише хук архівації `POST /api/ims/service-desk/archive`
- **Зріз OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **0 шляхів**, **0 операцій**

## 3. Оголошені дозволи

- `platform.tickets.read`
- `platform.tickets.manage`

## 4. Перевірений склад вихідних файлів

### `src/Backend/` (1 файл)

- `Services/IncidentService.php`

### `src/Frontend/` (0 файлів)

*(відсутні)*

### `database/` (1 файл)

- `migrations/0001_novus_control_plane_pg18.sql`

### `tests/` (0 файлів)

*(відсутні)*

### `src/Agent/` (0 файлів)

*(відсутні)*

## 5. Матриця активних кінцевих точок OpenAPI 3.1

У `panel-core` `0.12.1-dev` відсутні активні HTTP-маршрути Go для цього модуля (`docs/openapi.yaml` містить `paths: {}`).

## 6. Примітки щодо перевірки та пакування

- Запустіть `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` із кореня репозиторію `modules`.
- Архіви релізів вимагають наявності файлів `.tar.gz`, `.sha256` та `.sig.json` із підписом RSA-SHA256 та ідентифікатором ключа `sgc-novus-modules` перед запуском суворої перевірки підписів (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Відомі обмеження для цього модуля:

- Модуль-заглушка: 0 файлів фронтенду, 0 контролерів, 0 оголошених маршрутів, 0 виділених шляхів OpenAPI (`paths: {}`).
- Поле `slots.sidebar.order` у `registry/index.json` застаріло (`1` проти `17` на диску).
