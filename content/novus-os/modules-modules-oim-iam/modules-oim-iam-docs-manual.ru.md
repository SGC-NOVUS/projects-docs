---
id: module-oim-iam-manual
cluster: novus-os
category: modules-modules-oim-iam
order: 40
status: backend-only-in-modules
version: 1.0.0
title: "Управление доступом OIM / IAM — руководство пользователя и оператора"
description: "Разрешения, пошаговые рабочие процессы, переменные конфигурации и устранение неполадок для модуля oim-iam."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/oim-iam/docs/manual.md
managed_by: sync_private_docs
---
# Управление доступом OIM / IAM — руководство пользователя и оператора

> **Статус:** Активный Go-бэкенд (`iam`) · Только бэкенд в дереве `modules` · **ID модуля:** `oim-iam` · **Версия:** `1.0.0`

## 1. Обзор

Обеспечивает управление ролями, переключение состава разрешений, динамические группы политик OIM (условные списки разрешённых IP и правила step-up MFA) и правила доступа к путям VFS (`vfs_access_rules`). Go-бэкенд активен в `panel-core`, тогда как `modules/modules/oim-iam/src/Frontend/` содержит только 49-байтную заглушку `style.css` (UI находится в представлениях Users/Security в `panel-core`).

## 2. Необходимые разрешения и сопоставление ролей

### Активные разрешения среды выполнения Go (миграции `panel-core` `0014`, `0029`, `0042`)

- `iam.role.manage` (напрямую у `admin`, `global_admin`; наследуется `system_admin`)
- `access.identity.manage`

> **Примечание о предзаполнении ролей:** в `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` наследует `viewer` и **не получает никаких прямых дополнительных выдач**, пока администратор явно не назначит разрешения `platform.database.*`.

### Устаревшие строки, объявленные в `module.json`

- `platform.iam.admin`
- `platform.access.manage`

Чувствительные операции изменения могут возвращать HTTP **`423 step_up_required`**, запрашивая свежую проверку TOTP MFA перед повторной попыткой.

## 3. Пошаговый рабочий процесс

1. **Проведите аудит текущих ролей:** откройте **System -> Users** (раздел IAM) или вызовите `GET /api/iam/overview`, чтобы просмотреть 7 предзаполненных системных ролей и пользовательские роли.
2. **Настройте динамические группы политик:** создайте группу политик для привилегированных маршрутов с условными списками разрешённых IP VPN/офиса и принудительным step-up MFA (`423 step_up_required`).
3. **Управляйте правилами VFS:** ограничьте пути доступа для неадминистраторов с помощью `/api/iam/vfs-rules*` (никогда не выдавайте `platform.vfs.root` недоверенным ролям).
4. **Проверьте готовность:** выполните `novus-panel audit-oim-cutover` после массовых миграций политик.

## 4. Переменные окружения и средства управления средой выполнения

- Специфических обязательных переменных окружения для модуля нет.

## 5. Активные конечные точки Control-Plane (16 путей)

Полные схемы запросов/ответов и определения компонентов см. в [openapi.yaml](openapi.yaml).

| Метод(ы) | Путь | Описание |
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

## 6. Устранение неполадок

| Симптом / Ошибка | Решение |
| --- | --- |
| `novus-panel audit-oim-cutover` завершается с кодом `3` | Проверьте stdout на наличие заблокированных устаревших политик или несопоставленных записей ролей/разрешений перед переключением принудительного применения. |
| В `modules/oim-iam/src/Frontend/` нет файлов UI | Ожидаемое поведение — этот пакет плагина содержит только бэкенд в `modules/`; рабочие экраны IAM интегрированы в UI Users/Security внутри `panel-core`. |
| Действие возвращает `423 step_up_required` | Динамическая политика или маршрут требует свежей проверки TOTP MFA перед повторной попыткой. |

## 7. Известные оговорки

- `src/Frontend/Oim/style.css` — 49-байтная заглушка с комментарием (в каталоге этого модуля нет компонентов/представлений/маршрутов Vue).
- Устаревший `src/Backend/Modules/SecurityIAM/` дублирует более 85 маршрутов, не относящихся к IAM, из разделов `auth`, `sso`, `security`, `users` и `profile`.

## 8. Связанные руководства

- `panel-core/docs/user/roles-and-access.md`
- `panel-core/docs/api-reference/authentication.md`
