---
id: module-settings-technical-spec
cluster: novus-os
category: modules-modules-settings
order: 50
status: active
version: 1.1.0
title: Настройки платформы, брендинг, номенклатура и интеграции — техническая спецификация
description: 'Проверенный контракт манифеста, принадлежность Go-домена, полный перечень файлов, карта эндпоинтов OpenAPI 3.1 и статус подписи релизов для модуля settings.'
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/settings/docs/technical-spec.md
managed_by: sync_private_docs
---
# Настройки платформы, брендинг, номенклатура и интеграции — техническая спецификация

## 1. Паритет манифеста и реестра

| Поле | Значение |
| --- | --- |
| **ID / Slug** | `settings` |
| **Версия (`module.json` на диске)** | `1.1.0` |
| **Версия (`registry/index.json`)** | `1.0.0` |
| **Категория / Core** | `core` / `is_core=true` |
| **Режим выполнения** | `plugin` |
| **Контракт платформы** | `panel-agent-api@1.0.0` |
| **Класс провайдера (устаревший манифест)** | `Novus\Modules\Settings\ServiceProvider` |
| **Совместимость (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(устаревшее поле PHP — рабочая среда выполняется на Go `1.27`)* |
| **Установка при первоначальной настройке** | `false` |
| **Слот UI** | Боковое меню (`route: /settings`, `icon: settings`, `order: 12`, `label: sidebar.settings`) |
| **Зависимости** | Отсутствуют |
| **Артефакты релиза (`releases/settings/`)** | `1.0.0` (tar.gz, sha256, sig.json); `1.1.0` (tar.gz, sha256, NO-sig) |

## 2. Принадлежность Go Control-Plane (`panel-core`)

- **Статус:** Активен (Go Control-Plane · `matrices` отложено до v1.1)
- **Go-домены:** `internal/domains/settings` (7 маршрутов) + `branding` (7 маршрутов) + `nomenclature` (11 маршрутов) + `runtime` (`/api/integrations/*`, `/api/ref-options`, `/api/webhooks*`)
- **Срез OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **40 путей**, **40 операций**

## 3. Объявленные разрешения

- `platform.settings.read`
- `platform.settings.manage`

## 4. Проверенный перечень исходных файлов

### `src/Backend/` (12 файлов)

- `Controllers/IntegrationsController.php`
- `Controllers/NomenclatureController.php`
- `Controllers/SettingsController.php`
- `Routes/api_settings.php`
- `Services/Branding/BrandingService.php`
- `Services/Notifications/DiscordNotifier.php`
- `Services/Notifications/DiscordService.php`
- `Services/Notifications/MailService.php`
- `Services/Notifications/OperatorAlertSink.php`
- `Services/Notifications/TelegramNotifier.php`
- `Services/Notifications/TelegramService.php`
- `Services/Settings/SettingsService.php`

### `src/Frontend/` (16 файлов)

- `Settings/routes.ts`
- `Settings/style.css`
- `Settings/components/SettingsAppearanceTab.vue`
- `Settings/components/SettingsCoreTab.vue`
- `Settings/components/SettingsIntegrationsTab.vue`
- `Settings/components/SettingsNodesTab.vue`
- `Settings/components/SettingsNomenclatureTab.vue`
- `Settings/components/SettingsNotificationsTab.vue`
- `Settings/components/SettingsResourcePoolsTab.vue`
- `Settings/components/SettingsSecurityTab.vue`
- `Settings/components/SettingsSsoTab.vue`
- `Settings/components/SettingsSteamKeysTab.vue`
- `Settings/components/SettingsUsersTab.vue`
- `Settings/components/settingsPanelContext.js`
- `Settings/views/SettingsIndex.vue`
- `Settings/views/SettingsPanelFeatureModule.vue`

### `database/` (5 файлов)

- `migrations/0015_nomenclature_shared_counters_pg18.sql`
- `migrations/0016_nomenclature_i18n_and_format_pg18.sql`
- `migrations/0017_nomenclature_seed_en_uk_i18n_pg18.sql`
- `migrations/0018_nomenclature_strip_prefix_suffix_in_names_pg18.sql`
- `migrations/0019_panel_integrations_ssot_pg18.sql`

### `tests/` (0 файлов)

*(нет)*

### `src/Agent/` (0 файлов)

*(нет)*

## 5. Активная матрица эндпоинтов OpenAPI 3.1

| Метод(ы) | Путь | Описание |
| --- | --- | --- |
| `GET` | `/api/branding` | GET /api/branding |
| `POST` | `/api/branding/clear` | POST /api/branding/clear |
| `POST` | `/api/branding/panel-name` | POST /api/branding/panel-name |
| `POST` | `/api/branding/theme` | POST /api/branding/theme |
| `POST` | `/api/branding/title-template` | POST /api/branding/title-template |
| `POST` | `/api/branding/upload` | POST /api/branding/upload |
| `GET` | `/api/instances/next-id` | GET /api/instances/next-id |
| `GET` | `/api/integrations/cards` | GET /api/integrations/cards |
| `GET` | `/api/integrations/health` | GET /api/integrations/health |
| `GET` | `/api/integrations/master-key` | GET /api/integrations/master-key |
| `POST` | `/api/integrations/master-key/ack` | POST /api/integrations/master-key/ack |
| `GET` | `/api/integrations/modules/registry/status` | GET /api/integrations/modules/registry/status |
| `POST` | `/api/integrations/modules/registry/sync` | POST /api/integrations/modules/registry/sync |
| `POST` | `/api/integrations/save` | POST /api/integrations/save |
| `POST` | `/api/integrations/test` | POST /api/integrations/test |
| `GET` | `/api/nomenclature` | GET /api/nomenclature |
| `POST` | `/api/nomenclature/batch` | POST /api/nomenclature/batch |
| `POST` | `/api/nomenclature/preview` | POST /api/nomenclature/preview |
| `POST` | `/api/nomenclature/reset` | POST /api/nomenclature/reset |
| `POST` | `/api/nomenclature/update` | POST /api/nomenclature/update |
| `GET` | `/api/ref-options` | GET /api/ref-options |
| `GET` | `/api/settings/categories` | GET /api/settings/categories |
| `POST` | `/api/settings/delete` | POST /api/settings/delete |
| `POST` | `/api/settings/export` | POST /api/settings/export |
| `POST` | `/api/settings/import` | POST /api/settings/import |
| `GET` | `/api/settings/list` | GET /api/settings/list |
| `GET` | `/api/settings/nomenclature` | GET /api/settings/nomenclature |
| `POST` | `/api/settings/nomenclature/batch` | POST /api/settings/nomenclature/batch |
| `POST` | `/api/settings/nomenclature/preview` | POST /api/settings/nomenclature/preview |
| `POST` | `/api/settings/nomenclature/reset` | POST /api/settings/nomenclature/reset |
| `POST` | `/api/settings/nomenclature/update` | POST /api/settings/nomenclature/update |
| `POST` | `/api/settings/reveal` | POST /api/settings/reveal |
| `POST` | `/api/settings/set` | POST /api/settings/set |
| `GET` | `/api/webhooks` | GET /api/webhooks |
| `POST` | `/api/webhooks/create` | POST /api/webhooks/create |
| `POST` | `/api/webhooks/delete` | POST /api/webhooks/delete |
| `GET` | `/api/webhooks/get` | GET /api/webhooks/get |
| `POST` | `/api/webhooks/test` | POST /api/webhooks/test |
| `POST` | `/api/webhooks/update` | POST /api/webhooks/update |
| `GET` | `/branding-assets/{slot}` | Чтение изображения брендинга Go |

## 6. Заметки по валидации и упаковке

- Выполните `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` из корня репозитория `modules`.
- Для архивов релизов требуются файлы `.tar.gz`, `.sha256` и подпись RSA-SHA256 `.sig.json`, созданная ключом с идентификатором `sgc-novus-modules`, перед запуском строгой проверки подписей (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Известные ограничения для данного модуля:

- В архиве релиза `releases/settings/1.1.0/` отсутствует файл `.sig.json`; в `registry/index.json` по-прежнему указана версия `1.0.0`.
- Маршруты `/api/matrices*` из устаревшего `api_settings.php` отложены до v1.1 (`0` путей OpenAPI).
