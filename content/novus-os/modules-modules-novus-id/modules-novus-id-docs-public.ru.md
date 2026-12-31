---
id: module-novus-id-public
cluster: novus-os
category: modules-modules-novus-id
order: 20
status: active-standalone
version: 1.1.0
title: NOVUS•ID SSO и провайдер OIDC — публичная сводка
description: "Автономный провайдер идентификации OpenID Connect / OAuth 2.0 (`https://id.domain.com`, loopback `127.0.0.1:18086`), подписывающий JWT RS256 с PKCE S256, WebAuthn Passkeys, TOTP 2FA..."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/novus-id/docs/public.en.md
managed_by: sync_private_docs
---
# NOVUS•ID SSO и провайдер OIDC

- **ID модуля:** `novus-id`
- **Статус:** Активный (автономный Go-бинарный файл `novus-id` + `novusidadmin`)
- **Версия:** `1.1.0` (в реестре: `1.0.0`)
- **Режим выполнения:** `plugin`
- **Контракт платформы:** `panel-agent-api@1.0.0`
- **Активные пути OpenAPI 3.1:** 71 путь (79 операций)

## Сводка

Автономный провайдер идентификации OpenID Connect / OAuth 2.0 (`https://id.domain.com`, loopback `127.0.0.1:18086`), подписывающий JWT RS256 с PKCE S256, WebAuthn Passkeys, TOTP 2FA, привязкой социальных учётных записей, порталом учётной записи самообслуживания и пользовательскими приложениями OAuth2 (`0082`, не более 10 приложений, `is_trusted=false`).

## Возможности

- Обнаружение OIDC и JWKS (`/.well-known/openid-configuration`, `/.well-known/jwks.json`).
- Потоки OAuth 2.0 / OIDC (`/oauth/{authorize,consent,token,userinfo,revoke,logout}`) с принудительным использованием Authorization Code + PKCE `S256`.
- Встроенный интерфейс аутентификации (`/login`, `/register` с управлением через `NOVUS_ID_REGISTRATION_ENABLED`, `/auth/passkey/*`, `/auth/social/*`, `/auth/complete-profile/*`, `/auth/recovery/*`).
- Портал учётной записи самообслуживания (`/account` и `/api/v1/account/*`): профиль, аватар, язык/тема, пароль, TOTP, коды восстановления, Passkeys, сессии, привязанные приложения и собственные приложения OAuth2 (`/api/v1/account/oauth-apps*`).
- Администрирование в панели (`/api/novusid/admin/*`, `/api/sso/*`): собственный IdP vs внешний OIDC (горячая перезагрузка `sso_external`), доверенные клиенты, почтовые шлюзы, аудит/отзыв сессий и настройка TLS/Nginx в один клик.

## Текущие ограничения и оговорки

- В архиве релиза `releases/novus-id/1.1.0/` отсутствует файл `.sig.json`; в `registry/index.json` по-прежнему указана версия `1.0.0`.
- Вложенный устаревший манифест `src/Backend/Modules/NovusId/module.json` всё ещё объявляет `version: 0.1.0` (`beta`).
- Между `src/Backend/Modules/NovusId/Resources/js/` и `src/Frontend/NovusId/` существуют дублирующиеся компоненты Vue.
- Имена разрешений в `module.json` используют синтаксис с двоеточием (`auth:login`, `auth:users:read`, `auth:sessions:write`) вместо `platform.*`.

## Разрешения

- `auth:login`
- `auth:users:read`
- `auth:sessions:write`
