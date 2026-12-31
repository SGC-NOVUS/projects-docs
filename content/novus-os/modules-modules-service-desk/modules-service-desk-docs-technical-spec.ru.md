---
id: module-service-desk-technical-spec
cluster: novus-os
category: modules-modules-service-desk
order: 50
status: stub
version: 1.0.0
title: Service Desk (поддержка пользователей и тикеты) — техническая спецификация
description: Проверенный контракт манифеста, принадлежность домена Go, полный перечень
  файлов, карта конечных точек OpenAPI 3.1 и статус подписи релизов для модуля service-desk.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/service-desk/docs/technical-spec.md
managed_by: sync_private_docs
---
# Service Desk (поддержка пользователей и тикеты) — техническая спецификация

## 1. Паритет манифеста и реестра

| Поле | Значение |
| --- | --- |
| **ID / Slug** | `service-desk` |
| **Версия (`module.json` на диске)** | `1.0.0` |
| **Версия (`registry/index.json`)** | `1.0.0` |
| **Категория / Ядро** | `operations` / `is_core=false` |
| **Режим выполнения** | `plugin` |
| **Контракт платформы** | `panel-agent-api@1.0.0` |
| **Класс провайдера (устаревший манифест)** | `Novus\Modules\ServiceDesk\ServiceProvider` |
| **Совместимость (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(устаревшее поле PHP — актуальная среда выполнения: Go `1.27`)* |
| **Устанавливается при первичном запуске** | `false` |
| **Слот интерфейса** | Боковая панель (`route: /support`, `icon: life-buoy`, `order: 17`, `label: sidebar.service_desk`) *(в реестре устарело: `order: 1`)* |
| **Зависимости** | `novus-id` (>=1.0.0) |
| **Артефакты релиза (`releases/service-desk/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Принадлежность в Go Control-Plane (`panel-core`)

- **Статус:** Заглушка (без интерфейса, без маршрутов)
- **Домен(ы) Go:** Нет — внутри `internal/domains/ims` существует только хук архивации `POST /api/ims/service-desk/archive`
- **Срез OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **0 путей**, **0 операций**

## 3. Объявленные разрешения

- `platform.tickets.read`
- `platform.tickets.manage`

## 4. Проверенный состав исходных файлов

### `src/Backend/` (1 файл)

- `Services/IncidentService.php`

### `src/Frontend/` (0 файлов)

*(отсутствуют)*

### `database/` (1 файл)

- `migrations/0001_novus_control_plane_pg18.sql`

### `tests/` (0 файлов)

*(отсутствуют)*

### `src/Agent/` (0 файлов)

*(отсутствуют)*

## 5. Матрица активных конечных точек OpenAPI 3.1

В `panel-core` `0.12.1-dev` отсутствуют активные HTTP-маршруты Go для этого модуля (`docs/openapi.yaml` содержит `paths: {}`).

## 6. Примечания по проверке и упаковке

- Запустите `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` из корня репозитория `modules`.
- Архивы релизов требуют наличия файлов `.tar.gz`, `.sha256` и `.sig.json` с подписью RSA-SHA256 и идентификатором ключа `sgc-novus-modules` перед запуском строгой проверки подписей (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Известные ограничения для этого модуля:

- Модуль-заглушка: 0 файлов фронтенда, 0 контроллеров, 0 объявленных маршрутов, 0 выделенных путей OpenAPI (`paths: {}`).
- Поле `slots.sidebar.order` в `registry/index.json` устарело (`1` против `17` на диске).
