---
id: module-security-public
cluster: novus-os
category: modules-modules-security
order: 20
status: active
version: 1.0.0
title: "Центр безопасности, аутентификация, межсетевой экран и мастер-ключ — публичная сводка"
description: "Объединяет средства защиты платформы (межсетевой экран UFW, джейлы и разблокировки Fail2Ban, просмотр конфигурации SSH, Security Entrance, проверку работоспособности/инициализацию/восстановление мастер-ключа, Cloudflare KMS..."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/security/docs/public.en.md
managed_by: sync_private_docs
---
# Центр безопасности, аутентификация, межсетевой экран и мастер-ключ

- **ID модуля:** `security`
- **Статус:** Активен (Go Control-Plane)
- **Версия:** `1.0.0` (реестр: `1.0.0`)
- **Режим выполнения:** `plugin`
- **Контракт платформы:** `panel-agent-api@1.0.0`
- **Активные пути OpenAPI 3.1:** 54 пути (55 операций)

## Краткое описание

Объединяет средства защиты платформы (межсетевой экран UFW, джейлы и разблокировки Fail2Ban, просмотр конфигурации SSH, Security Entrance, проверку работоспособности/инициализацию/восстановление мастер-ключа, развёртывание Cloudflare KMS, ротацию секретов) вместе с локальным входом в панель, TOTP MFA, WebAuthn Passkeys, API-ключами, входом через социальные провайдеры и callback-эндпоинтами клиента OIDC SSO.

## Возможности

- Просмотр и управление правилами межсетевого экрана UFW на узле, а также его включение и выключение (`/api/security/firewall/*`).
- Список джейлов Fail2Ban, просмотр статуса и снятие блокировки с IP-адресов (`/api/security/fail2ban/*`).
- Просмотр конфигурации SSH (`/ssh/config`), управление Security Entrance (`/entrance`, `/entrance/save`) и проверка статуса 2FA (`/2fa/*`).
- Мониторинг центра безопасности (`/hub`), проверка работоспособности/инициализация/ключ восстановления мастер-ключа, развёртывание Cloudflare KMS и ротация секретов (`/secrets/rotate`).
- Обработка входа в панель, TOTP, WebAuthn Passkeys, API-ключей, социальных провайдеров, а также запуска, callback и MFA для OIDC SSO (`/api/auth/*`, `GET /api/client/account`).

## Текущие ограничения и оговорки

- `modules/security/docs/legacy/` содержит два исторических Markdown-файла на русском языке (исключены из публичного экспорта в `projects-docs`).
- Запечатывание через TPM2 (`tier3_tpm2_hardware_sealing`), упоминаемое в устаревших классах PHP, **не реализовано** в Go-загрузчике `novus-installer`.

## Разрешения

- `platform.security.read`
- `platform.security.manage`
