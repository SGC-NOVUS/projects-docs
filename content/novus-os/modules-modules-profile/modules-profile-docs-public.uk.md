---
id: module-profile-public
cluster: novus-os
category: modules-modules-profile
order: 20
status: active
version: 1.0.0
title: Профіль оператора, ключі Passkey, API-ключі та SSH-ключі — публічне зведення
description: "Особистий робочий простір облікового запису всередині панелі (`/profile`) для оновлення відображуваних метаданих, аватара, імені користувача, пароля, активних сесій, прив’язаних соціальних профілів, підключених SSO..."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/profile/docs/public.en.md
managed_by: sync_private_docs
---
# Профіль оператора, ключі Passkey, API-ключі та SSH-ключі

- **ID модуля:** `profile`
- **Статус:** Активний (Control-Plane на Go)
- **Версія:** `1.0.0` (реєстр: `1.0.0`)
- **Режим виконання:** `plugin`
- **Контракт платформи:** `panel-agent-api@1.0.0`
- **Активні шляхи OpenAPI 3.1:** 17 шляхів (18 операцій)

## Зведення

Особистий робочий простір облікового запису всередині панелі (`/profile`) для оновлення відображуваних метаданих, аватара, імені користувача, пароля, активних сесій, прив’язаних соціальних профілів, підключених сервісів SSO, ключа Steam API, клієнтських SSH-ключів, API-ключів (`GoAPIKeys.vue`) та ключів WebAuthn Passkeys (`GoPasskeys.vue`).

## Можливості

- Оновлення полів профілю, імені користувача, пароля, аватара (`avatar`, `avatar/clear`) і необов’язкового ключа Steam API (`steam/api-key`, `steam/api-key/clear`).
- Перегляд активних сесій та відкликання однієї сесії або всіх інших сесій (`sessions/revoke`, `sessions/revoke-others`).
- Керування прив’язаними соціальними профілями (`social/unlink`) та авторизованими сервісами SSO (`sso/services`, `sso/services/revoke`).
- Генерація, перегляд, додавання й видалення особистих відкритих SSH-ключів (`/api/client/account/ssh-keys*`).
- Реєстрація та відкликання ключів WebAuthn Passkeys (`GoPasskeys.vue`) і API-ключів з обмеженою областю доступу (`GoAPIKeys.vue`).

## Поточні обмеження та застереження

- Шлях `/api/client/account` належить до зрізу OpenAPI модуля `security` (власник — `security/delivery/http/api_keys.go`), тоді як шляхи SSH-ключів `/api/client/account/ssh-keys*` належать модулю `profile`.

## Дозволи

- `platform.profile.read`
- `platform.profile.manage`
