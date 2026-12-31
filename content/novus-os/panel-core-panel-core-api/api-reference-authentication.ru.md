---
id: panel-core-api-authentication
cluster: novus-os
category: panel-core-panel-core-api
order: 10
status: active
version: 0.12.1-dev
title: 'Справочник по аутентификации, SSO, MFA и OAuth2'
description: 'Полная Go-архитектура аутентификации для novus-panel и автономного novus-id: сессии, ключи API, Passkeys, TOTP, динамический внешний OIDC, step-up 423 и приложения OAuth2 самообслуживания.'
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/api-reference/authentication.md
managed_by: sync_private_docs
---
# Справочник по аутентификации, SSO, MFA и OAuth2

И **`novus-panel`** (`security`, `iam`, `novusidadmin`), и автономный **`novus-id`** реализуют полностью нативную аутентификацию на Go. Устаревшие PHP-cookie (`sgc_sso`) выведены из эксплуатации.

## 1. Поддерживаемые механизмы аутентификации

| Механизм | Эндпоинты (`novus-panel`) | Примечания |
| --- | --- | --- |
| **Cookie браузерной сессии** | `POST /api/auth/login`, `POST /api/auth/panel/login` | Устанавливает `__Host-novus-session` (`HttpOnly`, `Secure`). Защита по времени с фиктивным хешем (dummy-hash) снижает риск перебора пользователей. |
| **Bearer-ключ API** | `/api/auth/api-keys*`, `/api/client/account` | Программный доступ с ограниченными областями для автоматизации и клиентских интеграций. |
| **TOTP 2FA** | `/api/auth/panel/totp/verify`, enroll/register/challenge/verify/remove | Двухфакторная аутентификация через приложение-аутентификатор с одноразовыми кодами восстановления. |
| **WebAuthn Passkeys** | `/api/auth/passkeys/{register,verify,login,list,revoke}` | FIDO2 / Passkeys на базе `go-webauthn/webauthn`. **Обязательны** перед аутентификацией в качестве `system_admin`. |
| **Социальная аутентификация** | `providers`, `redirect`, `callback`, `unlink` | Привязанные внешние провайдеры идентификации с защитой от отвязки. |
| **OIDC SSO (собственный или внешний IdP)** | `/api/auth/sso/{start,callback,mfa}` | Authorization Code + **PKCE S256**. Настраивается через переменные окружения (`NOVUS_SSO_*`) или динамически в `panel_settings` (`sso_external`, горячая перезагрузка без перезапуска). |

## 2. Принудительный SSO и аварийный локальный вход

- **Перенаправление на основе БД (`enforce_panel_login`, коммит `a8d7e8e`):** когда опция включена в разделе **Настройки → Аутентификация (Внешний SSO)** — или когда активна переменная `NOVUS_SSO_ONLY` — неаутентифицированные запросы браузера перенаправляются непосредственно на сценарий SSO.
- **Аварийный локальный вход:** добавьте **`?local=1`** к адресу `https://panel.domain.com/login?local=1`, чтобы обойти автоматическое перенаправление SSO и войти по локальным учётным данным / Passkey, если внешний IdP недоступен.

## 3. Авторизация, RBAC и Step-Up (`423 step_up_required`)

- **Middleware:** `identityRouteBoundary` вычисляет `identityRoutePolicies`, `identityDomainPolicies`, необязательные проверки лицензии (`NOVUS_LICENSE_ENFORCEMENT`) и динамические группы политик OIM (включая условные белые списки IP).
- **Контракт кодов состояния HTTP:**
  - `401 Unauthorized` — отсутствует, истёк или недействителен ключ API / сессия.
  - `403 Forbidden` — аутентифицированная учётная запись не имеет нужного разрешения или области действия.
  - `423 Locked` (`step_up_required`) — для чувствительного действия требуется свежее подтверждение TOTP/MFA (step-up) перед повторной попыткой.

## 4. Автономный OIDC-провайдер `novus-id` (`https://id.domain.com`)

`novus-id` предоставляет **80 маршрутов** с ключами подписи **RS256** (`/etc/novus/id-go/active.pem`) и **PKCE S256** (код авторизации **`2m`**, токен доступа **`5m`**, токен обновления **`24h`**, области `openid`, `profile`, `email`, `account.manage`, типы грантов `authorization_code`, `refresh_token`, `client_credentials`):

| Группа | Эндпоинты |
| --- | --- |
| **Обнаружение и ключи** | `GET /.well-known/openid-configuration`, `GET /.well-known/jwks.json` (поддерживает выведенные из обращения ключи через `NOVUS_ID_RETIRED_JWKS_FILE` / `NOVUS_ID_RETIRED_PUBLIC_KEYS`) |
| **OAuth 2.0 / OIDC** | `/oauth/authorize`, `/oauth/token`, `/oauth/revoke`, `/oauth/userinfo`, `/oauth/logout` |
| **Размещённый UI аутентификации** | `/login`, `/register` (управляется `NOVUS_ID_REGISTRATION_ENABLED`), `/auth/{ui,gateway,login,social/providers,login/{provider},passkey/*,complete-profile/*,recovery/*}` |
| **Портал аккаунта** | `/account`, `/account/{password,sessions/revoke,applications/revoke,totp,totp/disable,passkeys/enroll}`, `/assets/clients/{client_id}/logo` |
| **API самообслуживания** | `/api/v1/account/*` (профиль, сессии, 2FA, Passkeys, подключённые приложения, **`/api/v1/account/oauth-apps*`**) |
| **Состояние (Health)** | `/health` (только loopback; снаружи блокируется Nginx с кодом `404`) |

### Собственные приложения OAuth2 в режиме самообслуживания (миграция `0082`)

Конечные пользователи могут регистрировать собственные приложения OAuth2 и управлять ими через `/api/v1/account/oauth-apps*` (и UI портала аккаунта):

- Выполняется через четыре функции PostgreSQL с `SECURITY DEFINER` (`0082_novus_id_oauth_clients_owner_pg18.sql`), что сохраняет для роли БД `novus_id` доступ **только на `SELECT`** к таблице `oauth_clients`.
- Проверяет владение через `owner_user_id`, принудительно устанавливает **`is_trusted = false`** (всегда отображается экран согласия), ограничивает каждого пользователя **10** собственными приложениями (`oauth_app_limit_reached`), генерирует идентификаторы `nid_app_` + 24 hex-символа и секреты `nsec_` + 48 hex-символов (bcrypt cost 10, показывается один раз), принудительно задаёт `confidential` + `["authorization_code","refresh_token"]` + `["openid","profile","email"]` и валидирует до **8 redirect URI только по HTTPS** (макс. `512` символов, без userinfo/`#fragment`).
- Поддерживает нормализацию redirect URI, ротацию секрета и необязательную загрузку логотипа клиента.
