---
id: module-novus-id-index
cluster: novus-os
category: modules-modules-novus-id
order: 10
status: active-standalone
version: 1.1.0
title: "Провайдер SSO та OIDC NOVUS•ID"
description: "Автономний провайдер ідентифікації OpenID Connect / OAuth 2.0 (`https://id.domain.com`, loopback `127.0.0.1:18086`), що підписує JWT-токени RS256 із PKCE S256, WebAuthn Passkeys, TOTP 2FA..."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/novus-id/docs/index.md
managed_by: sync_private_docs
---
# Провайдер SSO та OIDC NOVUS•ID

> **Статус:** Активний (автономний Go-бінарник `novus-id` + `novusidadmin`) · **ID модуля:** `novus-id` · **Версія на диску:** `1.1.0` · **Версія в реєстрі:** `1.0.0`

Автономний провайдер ідентифікації OpenID Connect / OAuth 2.0 (`https://id.domain.com`, loopback `127.0.0.1:18086`), що підписує JWT-токени RS256 із підтримкою PKCE S256, WebAuthn Passkeys, TOTP 2FA, прив’язки соціальних облікових записів, порталу самообслуговування Account Portal та користувацьких застосунків OAuth2 (`0082`, максимум 10 застосунків, `is_trusted=false`).

## Ключові можливості

- Виявлення OIDC і JWKS (`/.well-known/openid-configuration`, `/.well-known/jwks.json`).
- Потоки OAuth 2.0 / OIDC (`/oauth/{authorize,consent,token,userinfo,revoke,logout}`) з обов’язковим Authorization Code + PKCE `S256`.
- Вбудований інтерфейс автентифікації (`/login`, `/register` із керуванням через `NOVUS_ID_REGISTRATION_ENABLED`, `/auth/passkey/*`, `/auth/social/*`, `/auth/complete-profile/*`, `/auth/recovery/*`).
- Портал самообслуговування Account Portal (`/account` і `/api/v1/account/*`): профіль, аватар, мова й тема, пароль, TOTP, коди відновлення, Passkeys, сесії, прив’язані застосунки та власні застосунки OAuth2 (`/api/v1/account/oauth-apps*`).
- Адміністрування в панелі (`/api/novusid/admin/*`, `/api/sso/*`): власний IdP або зовнішній OIDC (гаряче перезавантаження `sso_external`), довірені клієнти, поштові шлюзи, аудит і відкликання сесій, а також налаштування TLS/Nginx в один клік.

## Розділи документації

| Документ | Аудиторія | Зміст |
| --- | --- | --- |
| [Короткий публічний огляд](public.en.md) | Усі користувачі | Стислий публічний огляд, що синхронізується з порталом документації |
| [Архітектура](architecture.md) | Інженери / SRE | Належність до Go control-plane, транспорт агента, зберігання в БД і операційні межі |
| [Посібник користувача та оператора](manual.md) | Користувачі / Оператори / Адміністратори | Дозволи, покроковий робочий процес, змінні середовища та усунення несправностей |
| [Технічна специфікація](technical-spec.md) | Розробники / Інтегратори | Перевірені метадані маніфесту, перелік вихідних файлів, усі активні маршрути (71) і статус пакування |
| [Зріз OpenAPI 3.1](openapi.yaml) | Інтегратори | Машиночитаний контракт (71 шлях, 79 операцій, вилучено з `panel-core`) |

## Пов’язана документація платформи

- `panel-core/docs/user/account-and-auth.md`
- `panel-core/docs/api-reference/authentication.md`
- `panel-core/docs/operators/sso-and-novus-id.md`
- `panel-core/docs/manual/system/novus_id.md`
