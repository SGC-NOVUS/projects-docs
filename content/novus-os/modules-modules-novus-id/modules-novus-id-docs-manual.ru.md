---
id: module-novus-id-manual
cluster: novus-os
category: modules-modules-novus-id
order: 40
status: active-standalone
version: 1.1.0
title: "NOVUS•ID SSO и провайдер OIDC — руководство пользователя и оператора"
description: "Разрешения, пошаговые рабочие процессы, переменные конфигурации и устранение неполадок для модуля novus-id."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/novus-id/docs/manual.md
managed_by: sync_private_docs
---
# NOVUS•ID SSO и провайдер OIDC — руководство пользователя и оператора

> **Статус:** Активен (автономный бинарный файл Go `novus-id` + `novusidadmin`) · **ID модуля:** `novus-id` · **Версия:** `1.1.0`

## 1. Обзор

Автономный провайдер идентификации OpenID Connect / OAuth 2.0 (`https://id.domain.com`, loopback `127.0.0.1:18086`), подписывающий JWT-токены алгоритмом RS256 с PKCE S256, поддержкой WebAuthn Passkeys, TOTP 2FA, привязкой социальных учётных записей, порталом самообслуживания (Account Portal) и пользовательскими приложениями OAuth2 (`0082`, максимум 10 приложений, `is_trusted=false`).

## 2. Необходимые разрешения и сопоставление ролей

### Активные разрешения среды выполнения Go (миграции `panel-core` `0014`, `0029`, `0042`)

- `platform.settings.manage` (для `/api/novusid/admin/*` и `/api/sso/*`)
- Область действия (scope) `account.manage` (для Bearer-токенов `/api/v1/account/*`)

> **Примечание об инициализации ролей:** В `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` наследует `viewer` и **не получает прямых дополнительных привилегий**, пока администратор явно не назначит разрешения `platform.database.*`.

### Устаревшие строки, объявленные в `module.json`

- `auth:login`
- `auth:users:read`
- `auth:sessions:write`

Критичные операции изменения могут возвращать HTTP **`423 step_up_required`**, запрашивая свежую проверку TOTP MFA перед повторной попыткой.

## 3. Пошаговый рабочий процесс

1. **Конечные пользователи — защита учётной записи:** Войдите на `https://id.domain.com/account`, подключите TOTP и сохраните коды восстановления офлайн, а также зарегистрируйте как минимум два ключа доступа WebAuthn Passkeys.
2. **Разработчики — создание собственного приложения OAuth2 (`0082`):** Откройте **Account Portal -> OAuth Apps**, укажите название приложения и HTTPS Redirect URI, при необходимости загрузите логотип, скопируйте Client ID и Secret (показываются один раз) и настройте поток Authorization Code + PKCE `S256` относительно `/.well-known/openid-configuration`.
3. **Администраторы — управление доверенными клиентами:** Используйте в панели **Administration -> Settings -> Authentication** или CLI `novus-id client-register <id> <redirect-uri>` / `client-rotate <id> <redirect-uri>`.
4. **Администраторы — ротация ключей подписи RSA:** Опубликуйте выводимый из эксплуатации открытый ключ в `NOVUS_ID_RETIRED_JWKS_FILE`, замените `active.pem`, перезапустите `novus-id`, убедитесь, что оба ключа присутствуют в `/.well-known/jwks.json`, а затем удалите старый ключ по истечении максимального TTL токена.

## 4. Переменные окружения и параметры среды выполнения

- `NOVUS_ID_HTTP_ADDR` (обязателен loopback `127.0.0.1:18086`)
- `NOVUS_ID_POSTGRES_DSN` (`novus_id`)
- `NOVUS_ID_ISSUER`
- `NOVUS_ID_SIGNER_FILE`
- `NOVUS_ID_PASSKEY_ORIGIN`
- `NOVUS_ID_REGISTRATION_ENABLED`
- `NOVUS_ID_RETIRED_JWKS_FILE`
- `NOVUS_ID_RETIRED_PUBLIC_KEYS`

## 5. Активные эндпоинты Control-Plane (71 путь)

Полные схемы запросов/ответов и определения компонентов см. в [openapi.yaml](openapi.yaml).

| Метод(ы) | Путь | Описание |
| --- | --- | --- |
| `GET` | `/.well-known/jwks.json` | GET /.well-known/jwks.json |
| `GET` | `/.well-known/openid-configuration` | GET /.well-known/openid-configuration |
| `GET` | `/api/novusid/admin/audit` | GET /api/novusid/admin/audit |
| `POST` | `/api/novusid/admin/audit/revoke-session` | POST /api/novusid/admin/audit/revoke-session |
| `GET` | `/api/novusid/admin/clients` | GET /api/novusid/admin/clients |
| `POST` | `/api/novusid/admin/clients/create` | POST /api/novusid/admin/clients/create |
| `POST` | `/api/novusid/admin/clients/delete` | POST /api/novusid/admin/clients/delete |
| `DELETE` | `/api/novusid/admin/clients/logo` | DELETE /api/novusid/admin/clients/logo |
| `POST` | `/api/novusid/admin/clients/logo/fetch` | POST /api/novusid/admin/clients/logo/fetch |
| `POST` | `/api/novusid/admin/clients/logo/upload` | POST /api/novusid/admin/clients/logo/upload |
| `POST` | `/api/novusid/admin/clients/rotate-secret` | POST /api/novusid/admin/clients/rotate-secret |
| `POST` | `/api/novusid/admin/clients/update` | POST /api/novusid/admin/clients/update |
| `GET`, `POST` | `/api/novusid/admin/external` | Чтение динамической конфигурации внешнего OIDC SSO из panel_settings |
| `POST` | `/api/novusid/admin/external/probe` | Проверка эндпоинта обнаружения (discovery) внешнего издателя OIDC |
| `GET` | `/api/novusid/admin/mail-gateways` | GET /api/novusid/admin/mail-gateways |
| `POST` | `/api/novusid/admin/mail-gateways/save` | POST /api/novusid/admin/mail-gateways/save |
| `POST` | `/api/novusid/admin/mail-gateways/test` | POST /api/novusid/admin/mail-gateways/test |
| `GET` | `/api/novusid/admin/overview` | GET /api/novusid/admin/overview |
| `GET` | `/api/novusid/admin/providers` | GET /api/novusid/admin/providers |
| `POST` | `/api/novusid/admin/providers/save` | POST /api/novusid/admin/providers/save |
| `POST` | `/api/novusid/admin/settings` | POST /api/novusid/admin/settings |
| `GET`, `POST` | `/api/sso/clients` | GET /api/sso/clients |
| `POST` | `/api/sso/clients/delete` | POST /api/sso/clients/delete |
| `POST` | `/api/sso/clients/secret` | POST /api/sso/clients/secret |
| `POST` | `/api/sso/clients/update` | POST /api/sso/clients/update |
| `GET` | `/api/sso/overview` | GET /api/sso/overview |
| `POST` | `/api/sso/settings` | POST /api/sso/settings |
| `GET` | `/api/v1/account/applications` | Список подключённых приложений OAuth |
| `POST` | `/api/v1/account/applications/revoke` | Отзыв разрешения приложения OAuth и его токенов |
| `GET` | `/api/v1/account/audit` | Список последних событий аудита безопасности учётной записи с IP и сводкой об устройстве |
| `GET` | `/api/v1/account/identities` | Список привязанных социальных профилей и доступных провайдеров |
| `POST` | `/api/v1/account/identities/link/{provider}` | Начало привязки провайдера социальной аутентификации к аутентифицированной учётной записи |
| `POST` | `/api/v1/account/identities/unlink` | Отвязка провайдера социальной аутентификации (блокирует удаление последнего способа входа) |
| `DELETE` | `/api/v1/account/identities/{provider}` | Отвязка провайдера социальной аутентификации (блокирует удаление последнего способа входа) |
| `GET`, `POST` | `/api/v1/account/oauth-apps` | Список пользовательских приложений OAuth2, созданных текущим пользователем |
| `POST` | `/api/v1/account/oauth-apps/delete` | Удаление пользовательского приложения OAuth2 |
| `POST` | `/api/v1/account/oauth-apps/rotate-secret` | Ротация секрета клиента для пользовательского приложения OAuth2 |
| `POST` | `/api/v1/account/oauth-apps/update` | Обновление Redirect URI или метаданных для пользовательского приложения OAuth2 |
| `GET` | `/api/v1/account/overview` | Полный обзор учётной записи NOVUS-ID (профиль, привязанные провайдеры, ключи доступа, сессии, приложения, аудит) |
| `GET` | `/api/v1/account/passkeys` | Список активных ключей доступа WebAuthn для учётной записи |
| `POST` | `/api/v1/account/passkeys/delete` | Отзыв ключа доступа (блокирует удаление последнего способа входа) |
| `POST` | `/api/v1/account/passkeys/register/finish` | Завершение регистрации ключа доступа WebAuthn |
| `POST` | `/api/v1/account/passkeys/register/options` | Начало регистрации ключа доступа WebAuthn |
| `DELETE` | `/api/v1/account/passkeys/{credential_id}` | Отзыв ключа доступа (блокирует удаление последнего способа входа) |
| `POST` | `/api/v1/account/password` | Смена пароля учётной записи с дополнительной проверкой MFA (step-up) |
| `GET`, `PATCH`, `POST` | `/api/v1/account/profile` | Чтение профиля учётной записи NOVUS-ID |
| `GET` | `/api/v1/account/sessions` | Список активных сессий учётной записи с реальным IP и разобранными метаданными устройства |
| `POST` | `/api/v1/account/sessions/revoke` | Отзыв конкретной сессии |
| `POST` | `/api/v1/account/sessions/revoke-others` | Отзыв всех сессий, кроме текущей |
| `POST` | `/api/v1/account/totp/confirm` | Подтверждение подключения TOTP и выпуск 10 одноразовых кодов восстановления |
| `POST` | `/api/v1/account/totp/disable` | Отключение TOTP и очистка кодов восстановления с проверкой step-up |
| `POST` | `/api/v1/account/totp/recovery-codes/regenerate` | Повторная генерация 10 одноразовых кодов восстановления с проверкой step-up |
| `POST` | `/api/v1/account/totp/reset` | Атомарный сброс секрета TOTP и перевыпуск кодов восстановления |
| `GET`, `POST` | `/api/v1/account/totp/setup` | Инициализация секрета подключения TOTP и запроса проверки |
| `GET`, `POST` | `/auth/complete-profile` | GET /auth/complete-profile |
| `POST` | `/auth/complete-profile/send-otp` | POST /auth/complete-profile/send-otp |
| `POST` | `/auth/complete-profile/verify-otp` | POST /auth/complete-profile/verify-otp |
| `GET` | `/auth/gateway` | GET /auth/gateway |
| `POST` | `/auth/login` | POST /auth/login |
| `GET` | `/auth/login/{provider}` | GET /auth/login/{provider} |
| `POST` | `/auth/passkey/login` | POST /auth/passkey/login |
| `POST` | `/auth/passkey/options` | POST /auth/passkey/options |
| `GET` | `/auth/social/callback` | GET /auth/social/callback |
| `GET` | `/auth/social/providers` | GET /auth/social/providers |
| `GET` | `/auth/social/redirect` | GET /auth/social/redirect |
| `GET` | `/auth/ui` | GET /auth/ui |
| `GET` | `/oauth/authorize` | GET /oauth/authorize |
| `GET` | `/oauth/consent` | GET /oauth/consent |
| `POST` | `/oauth/revoke` | POST /oauth/revoke |
| `POST` | `/oauth/token` | POST /oauth/token |
| `GET`, `POST` | `/oauth/userinfo` | GET /oauth/userinfo |

## 6. Устранение неполадок

| Симптом / Ошибка | Решение |
| --- | --- |
| `oauth_app_limit_reached` | Пользователь уже владеет максимальным числом приложений OAuth2 (**10**), установленным миграцией `0082`. Сначала удалите неиспользуемое приложение. |
| `identity_mfa_unavailable` | Вход под ролью `system_admin` требует предварительно зарегистрированного ключа доступа WebAuthn Passkey (`novus-panel bootstrap-passkey <NID>`). |
| Внешний запрос `GET https://id.domain.com/health` возвращает 404 | Ожидаемая мера безопасности — вместо этого опрашивайте `http://127.0.0.1:18086/health` локально по SSH. |
| Утерян пароль администратора | Выполните `novus-id recover-panel-password NID-0000000` на хосте с локальным Unix-сокетом `/var/run/postgresql:5432`. |

## 7. Известные ограничения и особенности

- В архиве релиза `releases/novus-id/1.1.0/` отсутствует `.sig.json`; в `registry/index.json` по-прежнему указана версия `1.0.0`.
- Вложенный устаревший манифест `src/Backend/Modules/NovusId/module.json` всё ещё объявляет `version: 0.1.0` (`beta`).
- Между каталогами `src/Backend/Modules/NovusId/Resources/js/` и `src/Frontend/NovusId/` существуют дублирующиеся компоненты Vue.
- Имена разрешений в `module.json` используют синтаксис с двоеточием (`auth:login`, `auth:users:read`, `auth:sessions:write`) вместо `platform.*`.

## 8. Связанные руководства

- `panel-core/docs/user/account-and-auth.md`
- `panel-core/docs/api-reference/authentication.md`
- `panel-core/docs/operators/sso-and-novus-id.md`
- `panel-core/docs/manual/system/novus_id.md`
