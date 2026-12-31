---
id: module-security-architecture
cluster: novus-os
category: modules-modules-security
order: 30
status: active
version: 1.0.0
title: "Центр безпеки, автентифікація, міжмережевий екран і майстер-ключ — Архітектура"
description: "Належність у Go Control-Plane, шлях виконання на агенті, межі даних і примітки щодо середовища виконання для модуля security."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/security/docs/architecture.md
managed_by: sync_private_docs
---
# Центр безпеки, автентифікація, міжмережевий екран і майстер-ключ — Архітектура

> **Статус:** Активний (Go Control-Plane) · **Режим середовища виконання:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Межа належності

- **Control-Plane (`panel-core`):** `internal/domains/security` (23 Go-файли; 19 маршрутів `/api/security/*` + 34 маршрути `/api/auth/*` + `GET /api/client/account`)
- **Застарілий PHP-маніфест плагіна (`modules/security/module.json`):** оголошує провайдер `Novus\Modules\Security\ServiceProvider` і `compatibility.php: >=8.5` як історичні метадані плагіна; активне середовище виконання працює виключно на Go (`novus-panel` / `novus-id`).
- **Слот інтерфейсу:** бічна панель (`route: /security`, `icon: shield-check`, `order: 14`, `label: sidebar.security`)
- **Залежності:** немає

## Примітки щодо архітектури середовища виконання

- Операції міжмережевого екрана та Fail2Ban делегуються `novus-agent` через підписані RPC `ExecuteWebsiteIntent` (`firewall.*`, `fail2ban.*`).
- Майстер-ключ Control-Plane використовує `NOVUS_HYBRID_AUTO_UNSEAL_V1` (`/etc/novus/secrets/master.sealed`, права `0640 root:novus`), передається через systemd `LoadCredential=` і прив'язується до `SHA-256(machine_id + primary_mac)`.
- Браузерна автентифікація встановлює cookie `__Host-novus-session` (`HttpOnly`, `Secure`) із захистом від атак за часом за допомогою фіктивного хешування (dummy-hash) під час перевірки паролів.
- Чутливі дії повертають HTTP `423 step_up_required` і вимагають свіжого підтвердження TOTP.
- Каталог `modules/security/docs/legacy/` зберігає два історичні документи реалізації російською мовою (виключені із синхронізації `projects-docs`).

## Змінні середовища, що впливають на цей модуль

- `NOVUS_MASTER_KEY_HYBRID_SEALED_PATH`
- `NOVUS_PANEL_JWT_SECRET`
- `NOVUS_SSO_ISSUER`
- `NOVUS_SSO_ONLY`
- `NOVUS_LICENSE_ENFORCEMENT`

## Структура дерева вихідного коду (`modules/security/`)

| Шар | Кількість файлів | Статус |
| --- | ---: | --- |
| `src/Backend/` | 29 | Застаріла еталонна реалізація на PHP |
| `src/Frontend/` | 3 | Вихідний код Vue / JS / CSS |
| `src/Agent/` | 0 | Логіка хост-агента міститься в `SGC-NOVUS/agent-core` |
| `database/` | 0 | Міграції PostgreSQL 18 (авторитетний набір у `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Файли автоматизованих тестів у репозиторії цього модуля |

## Відомі застереження

- `modules/security/docs/legacy/` містить два історичні Markdown-файли російською мовою (виключені з публічного експорту в `projects-docs`).
- Запечатування TPM2 (`tier3_tpm2_hardware_sealing`), згадуване в застарілих PHP-класах, **не реалізовано** в Go-завантажувачі `novus-installer`.
