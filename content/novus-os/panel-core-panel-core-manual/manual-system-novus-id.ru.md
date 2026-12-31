---
id: manual-system-novus-id
cluster: novus-os
category: panel-core-panel-core-manual
order: 90
status: active
version: 0.12.1-dev
title: Операционная сводка по NOVUS•ID
description: "Актуальная операционная сводка по автономному Go novus-id (OIDC/OAuth2, RS256, PKCE S256, Passkeys, TOTP, собственные OAuth2-приложения 0082) и интеграции с novusidadmin в панели."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/manual/system/novus_id.md
managed_by: sync_private_docs
---
# Операционная сводка по NOVUS•ID

**NOVUS•ID** — единый провайдер идентификации, SSO, MFA и OAuth 2.0 / OpenID Connect для NOVUS-OS, работающий как автономный Go-бинарник **`novus-id`** (`127.0.0.1:18086`, база данных **`novus_id`** на PostgreSQL 18) в паре с административными маршрутами панели в **`novus-panel`** (`internal/domains/novusidadmin`).

## 1. Основная поверхность данных (база данных `novus_id`)

- Основные таблицы: `users`, `roles`, `permissions`, `role_permissions`, `role_inheritance`, `user_roles`, `user_sessions`, `user_audit`, `user_identities`, `user_authenticators`, `user_mfa_challenges`, `user_permissions`, `permission_orders`, `vfs_access_rules`, `oauth_clients` (`0002` + логотипы `0076` + `owner_user_id` в `0082`), `nomenclature_sequences` и `nomenclature_counters` (`0015`–`0018`).
- Принадлежность миграций среды выполнения: `database/migrations_pg/0003_novus_id_runtime_pg18.sql`, `0014_novus_id_iam_vfs_baseline_pg18.sql`, `0029`, `0042`, `0076` и `0082_novus_id_oauth_clients_owner_pg18.sql`.
- Граница наименьших привилегий: рабочая роль `novus_id` имеет права **только SELECT** на `oauth_clients`; изменения пользовательских приложений выполняются через четыре функции `SECURITY DEFINER` (`novus_id_{create,update,rotate,delete}_owned_oauth_client`).

## 2. Контракт протокола и сессий

- **Подпись и PKCE:** `RS256` (`/etc/novus/id-go/active.pem`, `0600 novus_id:novus_id`) + `PKCE S256`.
- **Сроки действия токенов:** код авторизации `2m`, токен доступа `5m`, токен обновления `24h`.
- **Области (scopes):** `openid`, `profile`, `email`, `account.manage`.
- **Гранты:** `authorization_code`, `refresh_token`, `client_credentials`.
- **Сессионные cookies:** `__Host-novus_id_session` (портал учетной записи) и `__Host-novus-session` (панель — устаревшая `sgc_sso` выведена из эксплуатации).
- **URL обратного вызова соцсетей:** `https://id.domain.com/auth/social/callback` (поддерживаются `telegram`, `steam`, `google`, `discord`, `github`, `microsoft`, `gitlab`, `apple`, `custom_oidc`).
- **Предустановленные доверенные системные клиенты (`0002`):** `novus-panel`, `novus-life`.
- **Пользовательские приложения (`0082`):** `nid_app_` + 24 hex, `nsec_` + 48 hex (bcrypt cost 10), макс. `10` на пользователя (`oauth_app_limit_reached`), макс. `8` HTTPS-only URI перенаправления (без userinfo/`#fragment`, макс. `512` символов), фиксированный тип `confidential`, `is_trusted = false`.

## 3. Публичная номенклатура (`identity.nid`)

- Внутренние первичные ключи — **UUIDv7**; внешние ID пользователей используют префикс **`NID-`** + 7 цифр.
- `novus-installer` `v0.2.4-dev+` всегда резервирует **`NID-0000000`** для начального `global_admin`.

## 4. Безопасность и устранение неполадок

- Внешний запрос `GET https://id.domain.com/health` возвращает `404` через Nginx; проверяйте `http://127.0.0.1:18086/health` локально.
- Роль `system_admin` строго требует зарегистрированного WebAuthn Passkey (`identity_mfa_unavailable`).
- CLI восстановления пароля: `novus-id recover-panel-password NID-0000000` (требуется локальный Unix-сокет `/var/run/postgresql:5432`).
- Исчерпывающие пользовательские сценарии и описание каждого эндпоинта `/api/v1/account/*` см. в документах [Учетная запись, NOVUS•ID и аутентификация](../../user/account-and-auth.md) и [Справочник по аутентификации](../../api-reference/authentication.md).
