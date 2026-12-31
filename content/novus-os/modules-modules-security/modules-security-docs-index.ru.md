---
id: module-security-index
cluster: novus-os
category: modules-modules-security
order: 10
status: active
version: 1.0.0
title: "Центр безопасности, аутентификация, межсетевой экран и мастер-ключ"
description: "Объединяет средства безопасности платформы (межсетевой экран UFW, джейлы и разблокировки Fail2Ban, просмотр конфигурации SSH, Security Entrance, состояние/инициализация/восстановление мастер-ключа, Cloudflare KMS..."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/security/docs/index.md
managed_by: sync_private_docs
---
# Центр безопасности, аутентификация, межсетевой экран и мастер-ключ

> **Статус:** Активен (Go Control-Plane) · **ID модуля:** `security` · **Версия на диске:** `1.0.0` · **Версия в реестре:** `1.0.0`

Объединяет средства безопасности платформы (межсетевой экран UFW, джейлы и разблокировки Fail2Ban, просмотр конфигурации SSH, Security Entrance, состояние/инициализация/восстановление мастер-ключа, развёртывание Cloudflare KMS, ротация секретов) вместе с локальным входом в панель, TOTP MFA, WebAuthn Passkey, API-ключами, входом через соцсети и обратными вызовами OIDC SSO-клиента.

## Ключевые возможности

- Просмотр и управление правилами межсетевого экрана UFW на узле, а также включением/отключением его состояния (`/api/security/firewall/*`).
- Просмотр списка джейлов Fail2Ban, их статуса и разблокировка IP-адресов (`/api/security/fail2ban/*`).
- Просмотр конфигурации SSH (`/ssh/config`), управление Security Entrance (`/entrance`, `/entrance/save`) и проверка статуса 2FA (`/2fa/*`).
- Мониторинг центра безопасности (`/hub`), состояния/инициализации/ключа восстановления мастер-ключа, развёртывания Cloudflare KMS и ротации секретов (`/secrets/rotate`).
- Обработка входа в панель, TOTP, WebAuthn Passkey, API-ключей, социальных провайдеров и запуска/callback/MFA для OIDC SSO (`/api/auth/*`, `GET /api/client/account`).

## Разделы документации

| Документ | Аудитория | Содержание |
| --- | --- | --- |
| [Публичное резюме](public.en.md) | Все пользователи | Краткий публичный обзор, синхронизируемый с порталом документации |
| [Архитектура](architecture.md) | Инженеры / SRE | Принадлежность к Go Control-Plane, транспорт агента, хранилище БД и эксплуатационные границы |
| [Руководство пользователя и оператора](manual.md) | Пользователи / Операторы / Администраторы | Разрешения, пошаговый рабочий процесс, переменные окружения и устранение неполадок |
| [Техническая спецификация](technical-spec.md) | Разработчики / Интеграторы | Проверенные метаданные манифеста, перечень исходных файлов, все 54 активных маршрута и статус упаковки |
| [Срез OpenAPI 3.1](openapi.yaml) | Интеграторы | Машиночитаемый контракт (54 пути, 55 операций, извлечённых из `panel-core`) |

## Связанная документация платформы

- `panel-core/docs/user/administration.md`
- `panel-core/docs/security/hardening_guide.md`
- `panel-core/docs/operators/key-and-cert-rotation.md`
