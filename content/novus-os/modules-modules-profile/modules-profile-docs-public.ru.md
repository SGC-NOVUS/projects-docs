---
id: module-profile-public
cluster: novus-os
category: modules-modules-profile
order: 20
status: active
version: 1.0.0
title: Профиль оператора, ключи Passkey, API-ключи и SSH-ключи — публичная сводка
description: "Личное рабочее пространство учётной записи внутри панели (`/profile`) для обновления отображаемых метаданных, аватара, имени пользователя, пароля, активных сессий, привязанных социальных профилей, подключённых SSO..."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/profile/docs/public.en.md
managed_by: sync_private_docs
---
# Профиль оператора, ключи Passkey, API-ключи и SSH-ключи

- **ID модуля:** `profile`
- **Статус:** Активен (Control-Plane на Go)
- **Версия:** `1.0.0` (реестр: `1.0.0`)
- **Режим выполнения:** `plugin`
- **Контракт платформы:** `panel-agent-api@1.0.0`
- **Активные пути OpenAPI 3.1:** 17 путей (18 операций)

## Сводка

Личное рабочее пространство учётной записи внутри панели (`/profile`) для обновления отображаемых метаданных, аватара, имени пользователя, пароля, активных сессий, привязанных социальных профилей, подключённых сервисов SSO, ключа Steam API, клиентских SSH-ключей, API-ключей (`GoAPIKeys.vue`) и ключей WebAuthn Passkeys (`GoPasskeys.vue`).

## Возможности

- Обновление полей профиля, имени пользователя, пароля, аватара (`avatar`, `avatar/clear`) и необязательного ключа Steam API (`steam/api-key`, `steam/api-key/clear`).
- Просмотр активных сессий и отзыв одной сессии или всех остальных сессий (`sessions/revoke`, `sessions/revoke-others`).
- Управление привязанными социальными профилями (`social/unlink`) и авторизованными сервисами SSO (`sso/services`, `sso/services/revoke`).
- Генерация, просмотр, добавление и удаление личных открытых SSH-ключей (`/api/client/account/ssh-keys*`).
- Регистрация и отзыв ключей WebAuthn Passkeys (`GoPasskeys.vue`) и API-ключей с ограниченной областью доступа (`GoAPIKeys.vue`).

## Текущие ограничения и оговорки

- Путь `/api/client/account` относится к срезу OpenAPI модуля `security` (владелец — `security/delivery/http/api_keys.go`), тогда как пути SSH-ключей `/api/client/account/ssh-keys*` принадлежат модулю `profile`.

## Разрешения

- `platform.profile.read`
- `platform.profile.manage`
