---
id: module-security-architecture
cluster: novus-os
category: modules-modules-security
order: 30
status: active
version: 1.0.0
title: "Центр безопасности, аутентификация, межсетевой экран и мастер-ключ — Архитектура"
description: "Владение в Go Control-Plane, путь выполнения на агенте, границы данных и примечания по среде выполнения для модуля security."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/security/docs/architecture.md
managed_by: sync_private_docs
---
# Центр безопасности, аутентификация, межсетевой экран и мастер-ключ — Архитектура

> **Статус:** Активен (Go Control-Plane) · **Режим среды выполнения:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Граница владения

- **Control-Plane (`panel-core`):** `internal/domains/security` (23 Go-файла; 19 маршрутов `/api/security/*` + 34 маршрута `/api/auth/*` + `GET /api/client/account`)
- **Устаревший PHP-манифест плагина (`modules/security/module.json`):** объявляет провайдер `Novus\Modules\Security\ServiceProvider` и `compatibility.php: >=8.5` как исторические метаданные плагина; активная среда выполнения работает строго на Go (`novus-panel` / `novus-id`).
- **Слот интерфейса:** боковая панель (`route: /security`, `icon: shield-check`, `order: 14`, `label: sidebar.security`)
- **Зависимости:** нет

## Примечания по архитектуре среды выполнения

- Операции межсетевого экрана и Fail2Ban делегируются `novus-agent` через подписанные RPC `ExecuteWebsiteIntent` (`firewall.*`, `fail2ban.*`).
- Мастер-ключ Control-Plane использует `NOVUS_HYBRID_AUTO_UNSEAL_V1` (`/etc/novus/secrets/master.sealed`, права `0640 root:novus`), передаётся через systemd `LoadCredential=` и привязывается к `SHA-256(machine_id + primary_mac)`.
- Браузерная аутентификация устанавливает cookie `__Host-novus-session` (`HttpOnly`, `Secure`) с защитой от атак по времени с помощью фиктивного хеширования (dummy-hash) при проверке паролей.
- Чувствительные действия возвращают HTTP `423 step_up_required` и требуют свежего подтверждения TOTP.
- Каталог `modules/security/docs/legacy/` хранит два исторических документа реализации на русском языке (исключены из синхронизации `projects-docs`).

## Переменные окружения, влияющие на этот модуль

- `NOVUS_MASTER_KEY_HYBRID_SEALED_PATH`
- `NOVUS_PANEL_JWT_SECRET`
- `NOVUS_SSO_ISSUER`
- `NOVUS_SSO_ONLY`
- `NOVUS_LICENSE_ENFORCEMENT`

## Структура дерева исходного кода (`modules/security/`)

| Слой | Количество файлов | Статус |
| --- | ---: | --- |
| `src/Backend/` | 29 | Устаревшая эталонная реализация на PHP |
| `src/Frontend/` | 3 | Исходный код Vue / JS / CSS |
| `src/Agent/` | 0 | Логика хост-агента находится в `SGC-NOVUS/agent-core` |
| `database/` | 0 | Миграции PostgreSQL 18 (авторитетный набор в `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файлы автоматических тестов в репозитории этого модуля |

## Известные ограничения

- `modules/security/docs/legacy/` содержит два исторических Markdown-файла на русском языке (исключены из публичного экспорта в `projects-docs`).
- Запечатывание TPM2 (`tier3_tpm2_hardware_sealing`), упоминаемое в устаревших PHP-классах, **не реализовано** в Go-загрузчике `novus-installer`.
