---
id: module-oim-iam-manual
cluster: novus-os
category: modules-modules-oim-iam
order: 40
status: backend-only-in-modules
version: 1.0.0
title: "Керування доступом OIM / IAM — посібник користувача й оператора"
description: "Дозволи, покрокові робочі процеси, змінні конфігурації та усунення несправностей для модуля oim-iam."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/oim-iam/docs/manual.md
managed_by: sync_private_docs
---
# Керування доступом OIM / IAM — посібник користувача й оператора

> **Статус:** Активний Go-бекенд (`iam`) · Лише бекенд у дереві `modules` · **ID модуля:** `oim-iam` · **Версія:** `1.0.0`

## 1. Огляд

Забезпечує керування ролями, перемикання складу дозволів, динамічні групи політик OIM (умовні списки дозволених IP і правила step-up MFA) та правила доступу до шляхів VFS (`vfs_access_rules`). Go-бекенд активний у `panel-core`, тоді як `modules/modules/oim-iam/src/Frontend/` містить лише 49-байтну заглушку `style.css` (UI розміщено у представленнях Users/Security у `panel-core`).

## 2. Необхідні дозволи та зіставлення ролей

### Активні дозволи середовища виконання Go (міграції `panel-core` `0014`, `0029`, `0042`)

- `iam.role.manage` (безпосередньо у `admin`, `global_admin`; успадковується `system_admin`)
- `access.identity.manage`

> **Примітка щодо попереднього заповнення ролей:** у `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` успадковує `viewer` і **не отримує жодних прямих додаткових призначень**, доки адміністратор явно не призначить дозволи `platform.database.*`.

### Застарілі рядки, оголошені в `module.json`

- `platform.iam.admin`
- `platform.access.manage`

Чутливі операції зміни можуть повертати HTTP **`423 step_up_required`**, запитуючи свіжу перевірку TOTP MFA перед повторною спробою.

## 3. Покроковий робочий процес

1. **Проведіть аудит поточних ролей:** відкрийте **System -> Users** (розділ IAM) або викличте `GET /api/iam/overview`, щоб переглянути 7 попередньо заповнених системних ролей і користувацькі ролі.
2. **Налаштуйте динамічні групи політик:** створіть групу політик для привілейованих маршрутів з умовними списками дозволених IP VPN/офісу та примусовим step-up MFA (`423 step_up_required`).
3. **Керуйте правилами VFS:** обмежте шляхи доступу для неадміністраторів за допомогою `/api/iam/vfs-rules*` (ніколи не надавайте `platform.vfs.root` недовіреним ролям).
4. **Перевірте готовність:** виконайте `novus-panel audit-oim-cutover` після масових міграцій політик.

## 4. Змінні середовища та засоби керування середовищем виконання

- Специфічних обов'язкових змінних середовища для модуля немає.

## 5. Активні кінцеві точки Control-Plane (16 шляхів)

Повні схеми запитів/відповідей і визначення компонентів див. у [openapi.yaml](openapi.yaml).

| Метод(и) | Шлях | Опис |
| --- | --- | --- |
| `GET` | `/api/iam/overview` | GET /api/iam/overview |
| `GET` | `/api/iam/policy-group` | GET /api/iam/policy-group |
| `POST` | `/api/iam/policy-group/create` | POST /api/iam/policy-group/create |
| `POST` | `/api/iam/policy-group/delete` | POST /api/iam/policy-group/delete |
| `POST` | `/api/iam/policy-group/policy/toggle` | POST /api/iam/policy-group/policy/toggle |
| `POST` | `/api/iam/policy-group/role/toggle` | POST /api/iam/policy-group/role/toggle |
| `POST` | `/api/iam/policy-group/update` | POST /api/iam/policy-group/update |
| `GET` | `/api/iam/policy-groups` | GET /api/iam/policy-groups |
| `GET` | `/api/iam/role` | GET /api/iam/role |
| `POST` | `/api/iam/role/create` | POST /api/iam/role/create |
| `POST` | `/api/iam/role/delete` | POST /api/iam/role/delete |
| `POST` | `/api/iam/role/permission` | POST /api/iam/role/permission |
| `POST` | `/api/iam/role/update` | POST /api/iam/role/update |
| `GET` | `/api/iam/vfs-rules` | GET /api/iam/vfs-rules |
| `POST` | `/api/iam/vfs-rules/create` | POST /api/iam/vfs-rules/create |
| `POST` | `/api/iam/vfs-rules/delete` | POST /api/iam/vfs-rules/delete |

## 6. Усунення несправностей

| Симптом / Помилка | Вирішення |
| --- | --- |
| `novus-panel audit-oim-cutover` завершується з кодом `3` | Перевірте stdout на наявність заблокованих застарілих політик або незіставлених записів ролей/дозволів перед перемиканням примусового застосування. |
| У `modules/oim-iam/src/Frontend/` немає файлів UI | Очікувана поведінка — цей пакет плагіна містить лише бекенд у `modules/`; робочі екрани IAM інтегровано в UI Users/Security усередині `panel-core`. |
| Дія повертає `423 step_up_required` | Динамічна політика або маршрут вимагає свіжої перевірки TOTP MFA перед повторною спробою. |

## 7. Відомі застереження

- `src/Frontend/Oim/style.css` — 49-байтна заглушка з коментарем (у каталозі цього модуля немає компонентів/представлень/маршрутів Vue).
- Застарілий `src/Backend/Modules/SecurityIAM/` дублює понад 85 маршрутів, що не належать до IAM, із розділів `auth`, `sso`, `security`, `users` і `profile`.

## 8. Пов'язані посібники

- `panel-core/docs/user/roles-and-access.md`
- `panel-core/docs/api-reference/authentication.md`
