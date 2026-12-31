---
id: module-settings-index
cluster: novus-os
category: modules-modules-settings
order: 10
status: active
version: 1.1.0
title: "Налаштування платформи, брендинг, номенклатура та інтеграції"
description: "Центральний модуль конфігурації Control-Plane, що охоплює базові налаштування (Core), брендинг і теми (`branding-assets/{slot}`), канонічну номенклатуру ідентифікаторів (`NID`, `NOD`, `NGP`, `SVC`, `WEB`,..."
last_updated: '2026-12-31'
source_locale: en
locale: uk
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/settings/docs/index.md
managed_by: sync_private_docs
translation_status: translated
---
# Налаштування платформи, брендинг, номенклатура та інтеграції

> **Статус:** Активний (Control-Plane Go · `matrices` відкладено до v1.1) · **ID модуля:** `settings` · **Версія на диску:** `1.1.0` · **Версія в реєстрі:** `1.0.0`

Центральний модуль конфігурації Control-Plane, що охоплює базові налаштування (Core), брендинг і теми (`branding-assets/{slot}`), канонічну номенклатуру ідентифікаторів (`NID`, `NOD`, `NGP`, `SVC`, `WEB`, `TRX`, `TCK`, `AUD` тощо, підтримувані монотонними спільними/індивідуальними лічильниками PostgreSQL 18), сховище інтеграцій Integrations Vault (Cloudflare, SMTP, Telegram, AI), вебхуки та довідкові параметри (Reference Options).

## Ключові можливості

- Читання та оновлення базових налаштувань (`/api/settings/*`), довідкових параметрів (`/api/ref-options`) і вебхуків (`/api/webhooks*`).
- Керування текстом брендингу, шаблоном заголовка, завантаженням логотипа та ресурсами, що віддаються (`/api/branding*`, `GET /branding-assets/{slot}`).
- Налаштування спільних і потипових лічильників ID, префіксів, доповнення нулями (padding), діапазонів кроку, попереднього перегляду та скидання (`/api/nomenclature*`, `/api/settings/nomenclature*`, `/api/instances/next-id`).
- Керування зашифрованими секретами інтеграцій (`/api/integrations/*`: Cloudflare DNS, SMTP, Telegram, опціональні ендпоінти ШІ).

## Розділи документації

| Документ | Аудиторія | Зміст |
| --- | --- | --- |
| [Публічне резюме](public.en.md) | Усі користувачі | Стислий публічний огляд, що синхронізується з порталом документації |
| [Архітектура](architecture.md) | Інженери / SRE | Належність Go Control-Plane, транспорт агента, зберігання в БД та експлуатаційні межі |
| [Посібник користувача та оператора](manual.md) | Користувачі / Оператори / Адміністратори | Дозволи, покроковий робочий процес, змінні середовища та усунення несправностей |
| [Технічна специфікація](technical-spec.md) | Розробники / Інтегратори | Підтверджені метадані маніфесту, перелік вихідних файлів, усі 40 активних маршрутів і статус пакування |
| [Зріз OpenAPI 3.1](openapi.yaml) | Інтегратори | Машиночитний контракт (40 шляхів, 40 операцій, вилучених із `panel-core`) |

## Повʼязана документація платформи

- `panel-core/docs/user/administration.md`
- `panel-core/docs/reference/frontend-and-i18n.md`
- `panel-core/docs/operators/sso-and-novus-id.md`
