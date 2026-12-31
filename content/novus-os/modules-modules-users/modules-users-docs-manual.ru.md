---
id: module-users-manual
cluster: novus-os
category: modules-modules-users
order: 40
status: active
version: 1.0.0
title: "Каталог пользователей и жизненный цикл учётных записей — Руководство пользователя и оператора"
description: "Разрешения, пошаговые рабочие процессы, переменные конфигурации и устранение неполадок для модуля users."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/users/docs/manual.md
managed_by: sync_private_docs
---
# Каталог пользователей и жизненный цикл учётных записей — Руководство пользователя и оператора

> **Статус:** Активен (Go Control-Plane) · **ID модуля:** `users` · **Версия:** `1.0.0`

## 1. Обзор

Административный каталог для создания и приглашения операторов, проверки статуса и готовности MFA, назначения 7 предустановленных системных ролей, переключения состояния «активен / приостановлен», сброса TOTP/MFA, отзыва сессий, просмотра журналов аудита пользователей, обработки заявок на разрешения и контролируемой имперсонации.

## 2. Необходимые разрешения и сопоставление ролей

### Активные разрешения среды выполнения Go (миграции `panel-core` `0014`, `0029`, `0042`)

- `access.identity.read`
- `access.identity.manage`
- `access.user.manage` (назначается напрямую роли `admin`; наследуется вверх по иерархии)

> **Примечание о предустановке ролей:** в миграции `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` наследует `viewer` и **не получает дополнительных прямых прав**, пока администратор явно не назначит разрешения `platform.database.*`.

### Устаревшие строки, объявленные в `module.json`

- `platform.users.read`
- `platform.users.manage`

Критические операции изменения данных могут возвращать HTTP **`423 step_up_required`**, запрашивая свежее подтверждение TOTP MFA перед повторной попыткой.

## 3. Пошаговый рабочий процесс

1. **Создание или приглашение пользователя:** откройте **Система -> Пользователи -> Пригласить/Создать**, назначьте минимально достаточную роль (например, `viewer`, `operator`, `server_admin` или `db_manager`) и запишите присвоенный идентификатор `NID-`.
2. **Проверка готовности MFA:** отфильтруйте пользователей без TOTP/Passkey перед повышением их до `admin`, `global_admin` или `system_admin`.
3. **Реагирование на скомпрометированную учётную запись:** переведите статус в «приостановлен», нажмите **Отозвать все сессии**, при необходимости сбросьте MFA и проверьте временную шкалу **Аудит**.
4. **Обработка заявок на разрешения:** одобрите или отклоните ожидающие заявки в очереди с указанием обоснования.

## 4. Переменные окружения и параметры среды выполнения

- Обязательных переменных окружения, специфичных для этого модуля, нет.

## 5. Активные эндпоинты Control-Plane (20 путей)

Полные схемы запросов/ответов и определения компонентов приведены в [openapi.yaml](openapi.yaml).

| Метод(ы) | Путь | Сводка |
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

## 6. Устранение неполадок

| Симптом / ошибка | Решение |
| --- | --- |
| `identity_mfa_unavailable` после повышения до `system_admin` | Сначала зарегистрируйте WebAuthn Passkey (`novus-panel bootstrap-passkey <NID>` или через Профиль -> Безопасность), либо оставьте учётной записи роль `global_admin` на этапе первичной настройки. |
| Действие возвращает `forbidden` или `423` | Убедитесь, что вызывающий пользователь имеет `platform.users.manage`, и выполните подтверждение step-up TOTP при запросе. |

## 7. Известные ограничения

- Устаревшие PHP-файлы в `src/Backend/` заменены реализацией в `core-go/internal/domains/users`.

## 8. Связанные руководства

- `panel-core/docs/user/roles-and-access.md`
- `panel-core/docs/user/administration.md`
