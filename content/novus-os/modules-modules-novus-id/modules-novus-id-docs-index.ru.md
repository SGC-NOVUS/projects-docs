---
id: module-novus-id-index
cluster: novus-os
category: modules-modules-novus-id
order: 10
status: active-standalone
version: 1.1.0
title: "Провайдер SSO и OIDC NOVUS•ID"
description: "Автономный провайдер идентификации OpenID Connect / OAuth 2.0 (`https://id.domain.com`, loopback `127.0.0.1:18086`), подписывающий JWT-токены RS256 с PKCE S256, WebAuthn Passkeys, TOTP 2FA..."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/novus-id/docs/index.md
managed_by: sync_private_docs
---
# Провайдер SSO и OIDC NOVUS•ID

> **Статус:** Активен (автономный Go-бинарник `novus-id` + `novusidadmin`) · **ID модуля:** `novus-id` · **Версия на диске:** `1.1.0` · **Версия в реестре:** `1.0.0`

Автономный провайдер идентификации OpenID Connect / OAuth 2.0 (`https://id.domain.com`, loopback `127.0.0.1:18086`), подписывающий JWT-токены RS256 с поддержкой PKCE S256, WebAuthn Passkeys, TOTP 2FA, привязки социальных аккаунтов, портала самообслуживания Account Portal и пользовательских приложений OAuth2 (`0082`, максимум 10 приложений, `is_trusted=false`).

## Ключевые возможности

- Обнаружение OIDC и JWKS (`/.well-known/openid-configuration`, `/.well-known/jwks.json`).
- Потоки OAuth 2.0 / OIDC (`/oauth/{authorize,consent,token,userinfo,revoke,logout}`) с обязательным Authorization Code + PKCE `S256`.
- Встроенный интерфейс аутентификации (`/login`, `/register` с управлением через `NOVUS_ID_REGISTRATION_ENABLED`, `/auth/passkey/*`, `/auth/social/*`, `/auth/complete-profile/*`, `/auth/recovery/*`).
- Портал самообслуживания Account Portal (`/account` и `/api/v1/account/*`): профиль, аватар, язык и тема, пароль, TOTP, коды восстановления, Passkeys, сессии, привязанные приложения и собственные приложения OAuth2 (`/api/v1/account/oauth-apps*`).
- Администрирование в панели (`/api/novusid/admin/*`, `/api/sso/*`): собственный IdP или внешний OIDC (горячая перезагрузка `sso_external`), доверенные клиенты, почтовые шлюзы, аудит и отзыв сессий, а также настройка TLS/Nginx в один клик.

## Разделы документации

| Документ | Аудитория | Содержание |
| --- | --- | --- |
| [Краткий публичный обзор](public.en.md) | Все пользователи | Сжатый публичный обзор, синхронизируемый с порталом документации |
| [Архитектура](architecture.md) | Инженеры / SRE | Принадлежность к Go control-plane, транспорт агента, хранение в БД и операционные границы |
| [Руководство пользователя и оператора](manual.md) | Пользователи / Операторы / Администраторы | Разрешения, пошаговый рабочий процесс, переменные окружения и устранение неполадок |
| [Техническая спецификация](technical-spec.md) | Разработчики / Интеграторы | Проверенные метаданные манифеста, реестр исходных файлов, все активные маршруты (71) и статус упаковки |
| [Срез OpenAPI 3.1](openapi.yaml) | Интеграторы | Машиночитаемый контракт (71 путь, 79 операций, извлечено из `panel-core`) |

## Связанная документация платформы

- `panel-core/docs/user/account-and-auth.md`
- `panel-core/docs/api-reference/authentication.md`
- `panel-core/docs/operators/sso-and-novus-id.md`
- `panel-core/docs/manual/system/novus_id.md`
