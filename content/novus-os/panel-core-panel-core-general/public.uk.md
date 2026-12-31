---
id: panel-core-public-overview
cluster: novus-os
category: panel-core-panel-core-general
order: 5
status: active
version: 0.12.1-dev
title: 'Огляд панелі керування NOVUS-OS'
description: 'Публічний огляд платформи NOVUS-OS на базі Go: Control-Plane, провайдер ідентифікації, архітектура безпеки та екосистема модулів.'
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/public.en.md
managed_by: sync_private_docs
---
# Панель керування NOVUS-OS

**NOVUS-OS** — це автономна (self-hosted) платформа керування інфраструктурою, побудована як чистий Go Control-Plane (`novus-panel` + `novus-id`) у зв’язці з легковагими Go-агентами вузлів (`novus-agent`) та тимчасовим Go-установником (`novus-installer`).

## Ключові можливості

- **Єдина консоль у браузері:** керування вузлами Linux, Docker-серверами та ігровими серверами, вебсайтами за зворотним проксі та сертифікатами TLS, базами даних PostgreSQL і MariaDB, файлами/VFS/хмарними сховищами, автоматичним резервним копіюванням із Restore Drill, завданнями за розкладом, перевірками моніторингу та браузерними терміналами PTY.
- **Корпоративна ідентифікація (`novus-id`):** автономний провайдер OIDC / OAuth 2.0 із підтримкою RS256, PKCE S256, WebAuthn Passkeys, TOTP 2FA з кодами відновлення, динамічного зовнішнього OIDC SSO з гарячим перезавантаженням і самостійного керування власними застосунками OAuth2.
- **Рольовий та обмежений доступ:** 7 попередньо визначених системних ролей (`viewer`, `operator`, `server_admin`, `db_manager`, `admin`, `global_admin`, `system_admin`), динамічні політики OIM і додаткове підтвердження MFA (`423 step_up_required`).
- **Ешелонований захист:** обов’язковий TLS 1.3 / mTLS gRPC між панеллю та агентом, підпис запитів HMAC-SHA256, захист від повторного відтворення, апаратно-прив’язане сховище ключів `master.sealed`, ізоляція systemd і відсутність в орендарів доступу до секретів хоста.
- **Сучасний вбудований інтерфейс:** SPA/PWA на базі Vue 3.5 / Vite 8 / Tailwind CSS 4.3 зі світлою та темною темами й локалізацією `en`/`ru`/`uk`.

## Вимоги до середовища виконання

- **ОС сервера:** Ubuntu `22.04`–`26.10` або Debian `12`–`13` (`amd64` / `arm64`)
- **База даних:** PostgreSQL `18` (бази даних Control-Plane `novus_os`, `novus_id`, `novus_sd`); опціонально MariaDB `11.4+` для клієнтських баз даних
- **Зворотний проксі:** Nginx `1.27+` із TLS 1.2/1.3
- **Середовище виконання:** на промислових хостах не потрібні PHP або Node.js (Node.js 26 потрібен лише під час збирання)

Відомості про розгортання див. у розділі [Початок роботи](getting-started/README.md).
