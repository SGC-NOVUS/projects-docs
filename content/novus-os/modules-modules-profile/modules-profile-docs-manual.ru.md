---
id: module-profile-manual
cluster: novus-os
category: modules-modules-profile
order: 40
status: active
version: 1.0.0
title: Профиль оператора, ключи Passkey, API-ключи и SSH-ключи — руководство пользователя
  и оператора
description: Разрешения, пошаговые рабочие процессы, переменные конфигурации и устранение
  неполадок для модуля profile.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/profile/docs/manual.md
managed_by: sync_private_docs
---
# Профиль оператора, ключи Passkey, API-ключи и SSH-ключи — руководство пользователя и оператора

> **Статус:** Активен (Control-Plane на Go) · **ID модуля:** `profile` · **Версия:** `1.0.0`

## 1. Обзор

Личное рабочее пространство учётной записи внутри панели (`/profile`) для обновления отображаемых метаданных, аватара, имени пользователя, пароля, активных сессий, привязанных социальных профилей, подключённых сервисов SSO, ключа Steam API, клиентских SSH-ключей, API-ключей (`GoAPIKeys.vue`) и ключей WebAuthn Passkeys (`GoPasskeys.vue`).

## 2. Требуемые разрешения и соответствие ролей

### Активные разрешения среды выполнения Go (миграции `panel-core` `0014`, `0029`, `0042`)

- Аутентифицированная сессия (`panelRegistry.profile.module: null`, доступна всегда)

> **Примечание по заполнению ролей:** в `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` наследует `viewer` и **не получает прямых дополнительных прав**, пока администратор явно не назначит разрешения `platform.database.*`.

### Устаревшие строки, объявленные в `module.json`

- `platform.profile.read`
- `platform.profile.manage`

Критические операции изменения могут возвращать HTTP **`423 step_up_required`**, запрашивая повторную проверку TOTP MFA перед повторной попыткой.

## 3. Пошаговый рабочий процесс

1. **Подключите MFA сразу после первого входа:** откройте **Профиль → Безопасность**, включите TOTP и сохраните коды восстановления, затем зарегистрируйте не менее двух ключей Passkey.
2. **Создайте или добавьте SSH-ключи:** откройте **SSH Keys**, чтобы загрузить открытый ключ или сгенерировать пару ключей (сохраняйте закрытые ключи в автономном хранилище).
3. **Создайте API-ключи для автоматизации:** откройте **API Keys**, назначьте минимально необходимые области доступа, сразу скопируйте токен и передавайте его в заголовке `Authorization: Bearer <KEY>`.
4. **Периодически проверяйте сессии:** отзывайте неизвестные сессии и неиспользуемые подключённые сервисы SSO.

## 4. Переменные окружения и параметры среды выполнения

- Обязательные переменные окружения, специфичные для модуля, отсутствуют.

## 5. Активные конечные точки Control-Plane (17 путей)

Полные схемы запросов/ответов и определения компонентов приведены в [openapi.yaml](openapi.yaml).

| Метод(ы) | Путь | Описание |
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

## 6. Устранение неполадок

| Симптом / ошибка | Решение |
| --- | --- |
| Не удаётся отвязать провайдера входа через соцсети | В учётной записи должен оставаться хотя бы один активный способ аутентификации (пароль, Passkey или другой привязанный провайдер). |
| Загрузка аватара отклонена | Проверьте формат файла и ограничения на размер, заданные в Nginx и обработчике. |

## 7. Известные ограничения

- Путь `/api/client/account` относится к срезу OpenAPI модуля `security` (владелец — `security/delivery/http/api_keys.go`), тогда как пути SSH-ключей `/api/client/account/ssh-keys*` принадлежат модулю `profile`.

## 8. Связанные руководства

- `panel-core/docs/user/account-and-auth.md`
- `panel-core/docs/api-reference/authentication.md`
