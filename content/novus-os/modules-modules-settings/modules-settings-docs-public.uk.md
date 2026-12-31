---
id: module-settings-public
cluster: novus-os
category: modules-modules-settings
order: 20
status: active
version: 1.1.0
title: Налаштування платформи, брендинг, номенклатура та інтеграції — публічний огляд
description: 'Центральний модуль конфігурації Control-Plane: базові налаштування, брендинг і теми (`branding-assets/{slot}`), канонічна номенклатура ID (`NID`, `NOD`, `NGP`, `SVC`, `WEB`,...'
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/settings/docs/public.en.md
managed_by: sync_private_docs
---
# Налаштування платформи, брендинг, номенклатура та інтеграції

- **ID модуля:** `settings`
- **Статус:** Активний (Go Control-Plane · `matrices` відкладено до v1.1)
- **Версія:** `1.1.0` (реєстр: `1.0.0`)
- **Режим виконання:** `plugin`
- **Контракт платформи:** `panel-agent-api@1.0.0`
- **Активні шляхи OpenAPI 3.1:** 40 шляхів (40 операцій)

## Огляд

Центральний модуль конфігурації Control-Plane, що охоплює базові налаштування (Core), брендинг і теми (`branding-assets/{slot}`), канонічну номенклатуру ID (`NID`, `NOD`, `NGP`, `SVC`, `WEB`, `TRX`, `TCK`, `AUD` тощо на базі монотонних спільних та індивідуальних лічильників PostgreSQL 18), сховище інтеграцій (Cloudflare, SMTP, Telegram, AI), вебхуки та довідкові опції.

## Можливості

- Читання та оновлення базових налаштувань (`/api/settings/*`), довідкових опцій (`/api/ref-options`) і вебхуків (`/api/webhooks*`).
- Керування текстом брендингу, шаблоном заголовка, завантаженням логотипа й ресурсами, що віддаються (`/api/branding*`, `GET /branding-assets/{slot}`).
- Налаштування спільних і потипових лічильників ID, префіксів, доповнення нулями, діапазонів кроку, попередніх переглядів і скидань (`/api/nomenclature*`, `/api/settings/nomenclature*`, `/api/instances/next-id`).
- Керування зашифрованими секретами інтеграцій (`/api/integrations/*`: Cloudflare DNS, SMTP, Telegram, необов'язкові ендпоїнти AI).

## Поточні обмеження та примітки

- В архіві релізу `releases/settings/1.1.0/` відсутній файл `.sig.json`; у `registry/index.json` досі зазначено версію `1.0.0`.
- Маршрути `/api/matrices*` із застарілого `api_settings.php` відкладено до v1.1 (`0` шляхів OpenAPI).

## Дозволи

- `platform.settings.read`
- `platform.settings.manage`
