---
id: manual-system-novus-id
cluster: novus-os
category: panel-core-panel-core-manual
order: 90
status: active
version: 0.12.1-dev
title: Операційне зведення щодо NOVUS•ID
description: "Актуальне операційне зведення щодо автономного Go novus-id (OIDC/OAuth2, RS256, PKCE S256, Passkeys, TOTP, власні OAuth2-застосунки 0082) та інтеграції з novusidadmin у панелі."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/manual/system/novus_id.md
managed_by: sync_private_docs
---
# Операційне зведення щодо NOVUS•ID

**NOVUS•ID** — єдиний провайдер ідентифікації, SSO, MFA та OAuth 2.0 / OpenID Connect для NOVUS-OS, що працює як автономний Go-бінарник **`novus-id`** (`127.0.0.1:18086`, база даних **`novus_id`** на PostgreSQL 18) у парі з адміністративними маршрутами панелі в **`novus-panel`** (`internal/domains/novusidadmin`).

## 1. Основна поверхня даних (база даних `novus_id`)

- Основні таблиці: `users`, `roles`, `permissions`, `role_permissions`, `role_inheritance`, `user_roles`, `user_sessions`, `user_audit`, `user_identities`, `user_authenticators`, `user_mfa_challenges`, `user_permissions`, `permission_orders`, `vfs_access_rules`, `oauth_clients` (`0002` + логотипи `0076` + `owner_user_id` у `0082`), `nomenclature_sequences` і `nomenclature_counters` (`0015`–`0018`).
- Належність міграцій середовища виконання: `database/migrations_pg/0003_novus_id_runtime_pg18.sql`, `0014_novus_id_iam_vfs_baseline_pg18.sql`, `0029`, `0042`, `0076` і `0082_novus_id_oauth_clients_owner_pg18.sql`.
- Межа найменших привілеїв: робоча роль `novus_id` має права **лише SELECT** на `oauth_clients`; зміни власних застосунків користувачів виконуються через чотири функції `SECURITY DEFINER` (`novus_id_{create,update,rotate,delete}_owned_oauth_client`).

## 2. Контракт протоколу та сесій

- **Підпис і PKCE:** `RS256` (`/etc/novus/id-go/active.pem`, `0600 novus_id:novus_id`) + `PKCE S256`.
- **Терміни дії токенів:** код авторизації `2m`, токен доступу `5m`, токен оновлення `24h`.
- **Області (scopes):** `openid`, `profile`, `email`, `account.manage`.
- **Гранти:** `authorization_code`, `refresh_token`, `client_credentials`.
- **Сесійні cookies:** `__Host-novus_id_session` (портал облікового запису) та `__Host-novus-session` (панель — застарілу `sgc_sso` виведено з експлуатації).
- **URL зворотного виклику соцмереж:** `https://id.domain.com/auth/social/callback` (підтримуються `telegram`, `steam`, `google`, `discord`, `github`, `microsoft`, `gitlab`, `apple`, `custom_oidc`).
- **Попередньо налаштовані довірені системні клієнти (`0002`):** `novus-panel`, `novus-life`.
- **Власні застосунки користувачів (`0082`):** `nid_app_` + 24 hex, `nsec_` + 48 hex (bcrypt cost 10), макс. `10` на користувача (`oauth_app_limit_reached`), макс. `8` HTTPS-only URI переспрямування (без userinfo/`#fragment`, макс. `512` символів), фіксований тип `confidential`, `is_trusted = false`.

## 3. Публічна номенклатура (`identity.nid`)

- Внутрішні первинні ключі — **UUIDv7**; зовнішні ID користувачів використовують префікс **`NID-`** + 7 цифр.
- `novus-installer` `v0.2.4-dev+` завжди резервує **`NID-0000000`** для початкового `global_admin`.

## 4. Безпека та усунення несправностей

- Зовнішній запит `GET https://id.domain.com/health` повертає `404` через Nginx; перевіряйте `http://127.0.0.1:18086/health` локально.
- Роль `system_admin` суворо вимагає зареєстрованого WebAuthn Passkey (`identity_mfa_unavailable`).
- CLI відновлення пароля: `novus-id recover-panel-password NID-0000000` (потрібен локальний Unix-сокет `/var/run/postgresql:5432`).
- Вичерпні сценарії користувача та опис кожного ендпоінта `/api/v1/account/*` див. у документах [Обліковий запис, NOVUS•ID та автентифікація](../../user/account-and-auth.md) і [Довідник з автентифікації](../../api-reference/authentication.md).
