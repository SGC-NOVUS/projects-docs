---
id: module-profile-manual
cluster: novus-os
category: modules-modules-profile
order: 40
status: active
version: 1.0.0
title: Профіль оператора, ключі Passkey, API-ключі та SSH-ключі — посібник користувача
  й оператора
description: Дозволи, покрокові робочі процеси, змінні конфігурації та усунення несправностей
  для модуля profile.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/profile/docs/manual.md
managed_by: sync_private_docs
---
# Профіль оператора, ключі Passkey, API-ключі та SSH-ключі — посібник користувача й оператора

> **Статус:** Активний (Control-Plane на Go) · **ID модуля:** `profile` · **Версія:** `1.0.0`

## 1. Огляд

Особистий робочий простір облікового запису всередині панелі (`/profile`) для оновлення відображуваних метаданих, аватара, імені користувача, пароля, активних сесій, прив’язаних соціальних профілів, підключених сервісів SSO, ключа Steam API, клієнтських SSH-ключів, API-ключів (`GoAPIKeys.vue`) та ключів WebAuthn Passkeys (`GoPasskeys.vue`).

## 2. Потрібні дозволи та відповідність ролей

### Активні дозволи середовища виконання Go (міграції `panel-core` `0014`, `0029`, `0042`)

- Аутентифікована сесія (`panelRegistry.profile.module: null`, доступна завжди)

> **Примітка щодо початкового заповнення ролей:** у `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` успадковує `viewer` і **не отримує прямих додаткових прав**, доки адміністратор явно не призначить дозволи `platform.database.*`.

### Застарілі рядки, оголошені в `module.json`

- `platform.profile.read`
- `platform.profile.manage`

Критичні операції зміни можуть повертати HTTP **`423 step_up_required`**, вимагаючи повторної перевірки TOTP MFA перед повторною спробою.

## 3. Покроковий робочий процес

1. **Підключіть MFA одразу після першого входу:** відкрийте **Профіль → Безпека**, увімкніть TOTP і збережіть коди відновлення, потім зареєструйте щонайменше два ключі Passkey.
2. **Створіть або додайте SSH-ключі:** відкрийте **SSH Keys**, щоб завантажити відкритий ключ або згенерувати пару ключів (зберігайте закриті ключі в автономному сховищі).
3. **Створіть API-ключі для автоматизації:** відкрийте **API Keys**, надайте мінімально необхідні області доступу, одразу скопіюйте токен і передавайте його в заголовку `Authorization: Bearer <KEY>`.
4. **Періодично перевіряйте сесії:** відкликайте невідомі сесії та невикористані підключені сервіси SSO.

## 4. Змінні середовища та параметри середовища виконання

- Обов’язкові змінні середовища, специфічні для модуля, відсутні.

## 5. Активні кінцеві точки Control-Plane (17 шляхів)

Повні схеми запитів/відповідей та визначення компонентів наведено в [openapi.yaml](openapi.yaml).

| Метод(и) | Шлях | Опис |
| --- | --- | --- |
| `GET`, `POST` | `/api/client/account/ssh-keys` | GET /api/client/account/ssh-keys |
| `POST` | `/api/client/account/ssh-keys/delete` | POST /api/client/account/ssh-keys/delete |
| `POST` | `/api/client/account/ssh-keys/generate` | POST /api/client/account/ssh-keys/generate |
| `GET` | `/api/profile` | GET /api/profile |
| `POST` | `/api/profile/avatar` | POST /api/profile/avatar |
| `POST` | `/api/profile/avatar/clear` | POST /api/profile/avatar/clear |
| `GET` | `/api/profile/birthday-protocol` | GET /api/profile/birthday-protocol |
| `POST` | `/api/profile/password` | POST /api/profile/password |
| `POST` | `/api/profile/sessions/revoke` | POST /api/profile/sessions/revoke |
| `POST` | `/api/profile/sessions/revoke-others` | POST /api/profile/sessions/revoke-others |
| `POST` | `/api/profile/social/unlink` | POST /api/profile/social/unlink |
| `GET` | `/api/profile/sso/services` | GET /api/profile/sso/services |
| `POST` | `/api/profile/sso/services/revoke` | POST /api/profile/sso/services/revoke |
| `POST` | `/api/profile/steam/api-key` | POST /api/profile/steam/api-key |
| `POST` | `/api/profile/steam/api-key/clear` | POST /api/profile/steam/api-key/clear |
| `POST` | `/api/profile/update` | POST /api/profile/update |
| `POST` | `/api/profile/username` | POST /api/profile/username |

## 6. Усунення несправностей

| Симптом / помилка | Рішення |
| --- | --- |
| Не вдається відв’язати провайдера входу через соцмережі | В обліковому записі повинен залишатися принаймні один активний спосіб аутентифікації (пароль, Passkey або інший прив’язаний провайдер). |
| Завантаження аватара відхилено | Перевірте формат файлу та обмеження на розмір, задані в Nginx та обробнику. |

## 7. Відомі обмеження

- Шлях `/api/client/account` належить до зрізу OpenAPI модуля `security` (власник — `security/delivery/http/api_keys.go`), тоді як шляхи SSH-ключів `/api/client/account/ssh-keys*` належать модулю `profile`.

## 8. Пов’язані посібники

- `panel-core/docs/user/account-and-auth.md`
- `panel-core/docs/api-reference/authentication.md`
