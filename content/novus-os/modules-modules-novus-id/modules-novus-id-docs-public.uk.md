---
id: module-novus-id-public
cluster: novus-os
category: modules-modules-novus-id
order: 20
status: active-standalone
version: 1.1.0
title: NOVUS•ID SSO та провайдер OIDC — публічне зведення
description: "Автономний провайдер ідентифікації OpenID Connect / OAuth 2.0 (`https://id.domain.com`, loopback `127.0.0.1:18086`), що підписує JWT RS256 із PKCE S256, WebAuthn Passkeys, TOTP 2FA..."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/novus-id/docs/public.en.md
managed_by: sync_private_docs
---
# NOVUS•ID SSO та провайдер OIDC

- **ID модуля:** `novus-id`
- **Статус:** Активний (автономний Go-бінарний файл `novus-id` + `novusidadmin`)
- **Версія:** `1.1.0` (у реєстрі: `1.0.0`)
- **Режим виконання:** `plugin`
- **Контракт платформи:** `panel-agent-api@1.0.0`
- **Активні шляхи OpenAPI 3.1:** 71 шлях (79 операцій)

## Зведення

Автономний провайдер ідентифікації OpenID Connect / OAuth 2.0 (`https://id.domain.com`, loopback `127.0.0.1:18086`), що підписує JWT RS256 із PKCE S256, WebAuthn Passkeys, TOTP 2FA, прив'язкою соціальних облікових записів, порталом облікового запису самообслуговування та користувацькими застосунками OAuth2 (`0082`, щонайбільше 10 застосунків, `is_trusted=false`).

## Можливості

- Виявлення OIDC і JWKS (`/.well-known/openid-configuration`, `/.well-known/jwks.json`).
- Потоки OAuth 2.0 / OIDC (`/oauth/{authorize,consent,token,userinfo,revoke,logout}`) із примусовим використанням Authorization Code + PKCE `S256`.
- Вбудований інтерфейс автентифікації (`/login`, `/register` із керуванням через `NOVUS_ID_REGISTRATION_ENABLED`, `/auth/passkey/*`, `/auth/social/*`, `/auth/complete-profile/*`, `/auth/recovery/*`).
- Портал облікового запису самообслуговування (`/account` і `/api/v1/account/*`): профіль, аватар, мова/тема, пароль, TOTP, коди відновлення, Passkeys, сесії, прив'язані застосунки та власні застосунки OAuth2 (`/api/v1/account/oauth-apps*`).
- Адміністрування в панелі (`/api/novusid/admin/*`, `/api/sso/*`): власний IdP vs зовнішній OIDC (гаряче перезавантаження `sso_external`), довірені клієнти, поштові шлюзи, аудит/відкликання сесій і налаштування TLS/Nginx в один клік.

## Поточні обмеження та застереження

- В архіві релізу `releases/novus-id/1.1.0/` відсутній файл `.sig.json`; у `registry/index.json` досі зазначено версію `1.0.0`.
- Вкладений застарілий маніфест `src/Backend/Modules/NovusId/module.json` досі оголошує `version: 0.1.0` (`beta`).
- Між `src/Backend/Modules/NovusId/Resources/js/` і `src/Frontend/NovusId/` існують дубльовані компоненти Vue.
- Імена дозволів у `module.json` використовують синтаксис із двокрапкою (`auth:login`, `auth:users:read`, `auth:sessions:write`) замість `platform.*`.

## Дозволи

- `auth:login`
- `auth:users:read`
- `auth:sessions:write`
