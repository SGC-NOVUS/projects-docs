---
id: module-settings-technical-spec
cluster: novus-os
category: modules-modules-settings
order: 50
status: active
version: 1.1.0
title: Налаштування платформи, брендинг, номенклатура та інтеграції — технічна специфікація
description: 'Перевірений контракт маніфесту, належність Go-домену, повний перелік файлів, карта ендпоїнтів OpenAPI 3.1 і статус підпису релізів для модуля settings.'
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/settings/docs/technical-spec.md
managed_by: sync_private_docs
---
# Налаштування платформи, брендинг, номенклатура та інтеграції — технічна специфікація

## 1. Паритет маніфесту та реєстру

| Поле | Значення |
| --- | --- |
| **ID / Slug** | `settings` |
| **Версія (`module.json` на диску)** | `1.1.0` |
| **Версія (`registry/index.json`)** | `1.0.0` |
| **Категорія / Core** | `core` / `is_core=true` |
| **Режим виконання** | `plugin` |
| **Контракт платформи** | `panel-agent-api@1.0.0` |
| **Клас провайдера (застарілий маніфест)** | `Novus\Modules\Settings\ServiceProvider` |
| **Сумісність (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(застаріле поле PHP — робоче середовище виконується на Go `1.27`)* |
| **Встановлення під час початкового налаштування** | `false` |
| **Слот UI** | Бічне меню (`route: /settings`, `icon: settings`, `order: 12`, `label: sidebar.settings`) |
| **Залежності** | Відсутні |
| **Артефакти релізу (`releases/settings/`)** | `1.0.0` (tar.gz, sha256, sig.json); `1.1.0` (tar.gz, sha256, NO-sig) |

## 2. Належність Go Control-Plane (`panel-core`)

- **Статус:** Активний (Go Control-Plane · `matrices` відкладено до v1.1)
- **Go-домени:** `internal/domains/settings` (7 маршрутів) + `branding` (7 маршрутів) + `nomenclature` (11 маршрутів) + `runtime` (`/api/integrations/*`, `/api/ref-options`, `/api/webhooks*`)
- **Зріз OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **40 шляхів**, **40 операцій**

## 3. Оголошені дозволи

- `platform.settings.read`
- `platform.settings.manage`

## 4. Перевірений перелік вихідних файлів

### `src/Backend/` (12 файлів)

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

### `src/Frontend/` (16 файлів)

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

### `database/` (5 файлів)

- `migrations/0015_nomenclature_shared_counters_pg18.sql`
- `migrations/0016_nomenclature_i18n_and_format_pg18.sql`
- `migrations/0017_nomenclature_seed_en_uk_i18n_pg18.sql`
- `migrations/0018_nomenclature_strip_prefix_suffix_in_names_pg18.sql`
- `migrations/0019_panel_integrations_ssot_pg18.sql`

### `tests/` (0 файлів)

*(немає)*

### `src/Agent/` (0 файлів)

*(немає)*

## 5. Активна матриця ендпоїнтів OpenAPI 3.1

| Метод(и) | Шлях | Опис |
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
| `GET` | `/branding-assets/{slot}` | Читання зображення брендингу Go |

## 6. Нотатки щодо валідації та пакування

- Виконайте `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` із кореня репозиторію `modules`.
- Для архівів релізів потрібні файли `.tar.gz`, `.sha256` і підпис RSA-SHA256 `.sig.json`, створений ключем з ідентифікатором `sgc-novus-modules`, перед запуском суворої перевірки підписів (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Відомі обмеження для цього модуля:

- В архіві релізу `releases/settings/1.1.0/` відсутній файл `.sig.json`; у `registry/index.json` досі зазначено версію `1.0.0`.
- Маршрути `/api/matrices*` із застарілого `api_settings.php` відкладено до v1.1 (`0` шляхів OpenAPI).
