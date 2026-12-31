---
id: module-users-manual
cluster: novus-os
category: modules-modules-users
order: 40
status: active
version: 1.0.0
title: "Каталог користувачів і життєвий цикл облікових записів — Посібник користувача та оператора"
description: "Дозволи, покрокові робочі процеси, змінні конфігурації та усунення несправностей для модуля users."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/users/docs/manual.md
managed_by: sync_private_docs
---
# Каталог користувачів і життєвий цикл облікових записів — Посібник користувача та оператора

> **Статус:** Активний (Go Control-Plane) · **ID модуля:** `users` · **Версія:** `1.0.0`

## 1. Огляд

Адміністративний каталог для створення та запрошення операторів, перевірки статусу й готовності MFA, призначення 7 попередньо визначених системних ролей, перемикання стану «активний / призупинений», скидання TOTP/MFA, відкликання сесій, перегляду журналів аудиту користувачів, опрацювання заявок на дозволи та контрольованої імперсонації.

## 2. Необхідні дозволи та зіставлення ролей

### Активні дозволи середовища виконання Go (міграції `panel-core` `0014`, `0029`, `0042`)

- `access.identity.read`
- `access.identity.manage`
- `access.user.manage` (надається напряму ролі `admin`; успадковується вгору по ієрархії)

> **Примітка щодо ініціалізації ролей:** у міграції `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` успадковує `viewer` і **не отримує жодних додаткових прямих прав**, доки адміністратор явно не призначить дозволи `platform.database.*`.

### Застарілі рядки, оголошені в `module.json`

- `platform.users.read`
- `platform.users.manage`

Критичні операції зміни даних можуть повертати HTTP **`423 step_up_required`**, вимагаючи свіжого підтвердження TOTP MFA перед повторною спробою.

## 3. Покроковий робочий процес

1. **Створення або запрошення користувача:** відкрийте **Система -> Користувачі -> Запросити/Створити**, призначте найменшу достатню роль (наприклад, `viewer`, `operator`, `server_admin` або `db_manager`) і занотуйте присвоєний ідентифікатор `NID-`.
2. **Аудит готовності MFA:** відфільтруйте користувачів без TOTP/Passkey перед підвищенням їх до `admin`, `global_admin` або `system_admin`.
3. **Реагування на скомпрометований обліковий запис:** перемкніть статус на «призупинений», натисніть **Відкликати всі сесії**, за потреби скиньте MFA та перегляньте часову шкалу **Аудит**.
4. **Опрацювання заявок на дозволи:** схваліть або відхиліть заявки в черзі із зазначенням обґрунтування.

## 4. Змінні середовища та параметри середовища виконання

- Обов'язкових змінних середовища, специфічних для цього модуля, немає.

## 5. Активні ендпоінти Control-Plane (20 шляхів)

Повні схеми запитів/відповідей та визначення компонентів наведено в [openapi.yaml](openapi.yaml).

| Метод(и) | Шлях | Підсумок |
| --- | --- | --- |
| `GET` | `/api/users` | GET /api/users |
| `GET` | `/api/users/audit` | GET /api/users/audit |
| `GET` | `/api/users/authenticators` | GET /api/users/authenticators |
| `GET` | `/api/users/chronology` | GET /api/users/chronology |
| `POST` | `/api/users/create` | POST /api/users/create |
| `GET` | `/api/users/get` | GET /api/users/get |
| `GET` | `/api/users/identities` | GET /api/users/identities |
| `POST` | `/api/users/impersonate` | POST /api/users/impersonate |
| `POST` | `/api/users/impersonate/stop` | POST /api/users/impersonate/stop |
| `GET` | `/api/users/orders` | GET /api/users/orders |
| `POST` | `/api/users/orders/approve` | POST /api/users/orders/approve |
| `POST` | `/api/users/orders/create` | POST /api/users/orders/create |
| `POST` | `/api/users/orders/deny` | POST /api/users/orders/deny |
| `POST` | `/api/users/reset-mfa` | POST /api/users/reset-mfa |
| `POST` | `/api/users/reset-totp` | POST /api/users/reset-totp |
| `POST` | `/api/users/role` | POST /api/users/role |
| `POST` | `/api/users/session/revoke` | POST /api/users/session/revoke |
| `GET` | `/api/users/sessions` | GET /api/users/sessions |
| `POST` | `/api/users/sessions/revoke-all` | POST /api/users/sessions/revoke-all |
| `POST` | `/api/users/toggle` | POST /api/users/toggle |

## 6. Усунення несправностей

| Симптом / помилка | Рішення |
| --- | --- |
| `identity_mfa_unavailable` після підвищення до `system_admin` | Спочатку зареєструйте WebAuthn Passkey (`novus-panel bootstrap-passkey <NID>` або через Профіль -> Безпека), або залиште обліковому запису роль `global_admin` під час первинного налаштування. |
| Дія повертає `forbidden` або `423` | Переконайтеся, що поточний користувач має `platform.users.manage`, і пройдіть підтвердження step-up TOTP за запитом. |

## 7. Відомі застереження

- Застарілі PHP-файли в `src/Backend/` замінено реалізацією в `core-go/internal/domains/users`.

## 8. Пов'язані посібники

- `panel-core/docs/user/roles-and-access.md`
- `panel-core/docs/user/administration.md`
