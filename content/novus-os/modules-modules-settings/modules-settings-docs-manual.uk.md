---
id: module-settings-manual
cluster: novus-os
category: modules-modules-settings
order: 40
status: active
version: 1.1.0
title: Налаштування платформи, брендинг, номенклатура й інтеграції — посібник користувача та оператора
description: 'Права доступу, покрокові робочі процеси експлуатації, змінні конфігурації та усунення несправностей для модуля settings.'
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/settings/docs/manual.md
managed_by: sync_private_docs
---
# Налаштування платформи, брендинг, номенклатура й інтеграції — посібник користувача та оператора

> **Статус:** Активний (Go Control-Plane · `matrices` відкладено до v1.1) · **ID модуля:** `settings` · **Версія:** `1.1.0`

## 1. Огляд

Центральний модуль конфігурації Control-Plane, що охоплює основні налаштування, брендинг і теми (`branding-assets/{slot}`), канонічну номенклатуру ID (`NID`, `NOD`, `NGP`, `SVC`, `WEB`, `TRX`, `TCK`, `AUD` тощо на базі монотонних спільних/індивідуальних лічильників PostgreSQL 18), сховище інтеграцій (Cloudflare, SMTP, Telegram, AI), вебхуки та довідкові параметри.

## 2. Необхідні права доступу та зіставлення ролей

### Активні права середовища виконання Go (міграції `panel-core` `0014`, `0029`, `0042`)

- `platform.settings.manage`
- `platform.api_token.reveal` (критичне)

> **Примітка щодо початкового заповнення ролей:** У `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` успадковує `viewer` і **не отримує додаткових прямих прав**, доки адміністратор явно не призначить дозволи `platform.database.*`.

### Застарілі рядки, оголошені в `module.json`

- `platform.settings.read`
- `platform.settings.manage`

Чутливі змінювальні запити можуть повертати HTTP **`423 step_up_required`**, вимагаючи свіжого підтвердження TOTP MFA перед повторною спробою.

## 3. Покроковий робочий процес експлуатації

1. **Налаштування брендингу:** Відкрийте **Адміністрування -> Налаштування -> Зовнішній вигляд**, задайте назву платформи, завантажте логотип (`<= 3 MiB`) і перемкніть світлу/темну тему за замовчуванням.
2. **Обережне налаштування номенклатури:** Відкрийте **Налаштування -> Номенклатура**. Перемикайте окремі послідовності лише за потреби нестандартного префікса/ширини/кроку; пам’ятайте, що лічильники строго монотонні й не можуть зменшуватися.
3. **Налаштування SMTP та інтеграцій:** Укажіть облікові дані поштового шлюзу, використовуючи організаційні поштові скриньки (наприклад, `security@domain.com`, `notify@domain.com`), і виконайте перевірки справності.
4. **Налаштування SSO:** Перейдіть на вкладку «Автентифікація/SSO» (документовано в `novus-id` і `panel-core/docs/operators/sso-and-novus-id.md`).

## 4. Змінні середовища та засоби керування виконанням

- `CLOUDFLARE_API_TOKEN`
- `TELEGRAM_BOT_TOKEN`
- `GEMINI_API_KEY`
- `OPENAI_API_KEY`
- `NOVUS_PANEL_ENV_FILE`

## 5. Активні кінцеві точки Control-Plane (40 шляхів)

Повні схеми запитів/відповідей і визначення компонентів див. у [openapi.yaml](openapi.yaml).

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
| `GET` | `/branding-assets/{slot}` | Отримати зображення брендингу Go |

## 6. Усунення несправностей

| Симптом / помилка | Рішення |
| --- | --- |
| `409 counter_value_would_repeat_id` | Спроба зменшити лічильник номенклатури нижче вже виданого значення. Установіть значення >= поточного верхнього порога. |
| Завантаження логотипа повертає 413 | Переконайтеся, що завантажуване зображення брендингу не перевищує обмеження Nginx `3 MiB` на `/api/branding/upload`. |
| Невідповідність теми після ручного редагування БД | `themes.css` пов’язує псевдоніми `neon_blue`/`neon-blue` і `midnight`/`nebula`; переконайтеся, що `active_theme` містить лише `[a-z0-9_-]`. |

## 7. Відомі обмеження

- В архіві релізу `releases/settings/1.1.0/` відсутній файл `.sig.json`; у `registry/index.json` досі зазначена версія `1.0.0`.
- Маршрути `/api/matrices*` із застарілого `api_settings.php` відкладено до v1.1 (`0` шляхів OpenAPI).

## 8. Пов’язані посібники

- `panel-core/docs/user/administration.md`
- `panel-core/docs/reference/frontend-and-i18n.md`
- `panel-core/docs/operators/sso-and-novus-id.md`
