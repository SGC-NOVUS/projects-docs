---
id: panel-core-public-overview
cluster: novus-os
category: panel-core-panel-core-general
order: 5
status: active
version: 0.12.1-dev
title: 'Обзор панели управления NOVUS-OS'
description: 'Публичный обзор платформы NOVUS-OS на базе Go: Control-Plane, провайдер идентификации, архитектура безопасности и экосистема модулей.'
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/public.en.md
managed_by: sync_private_docs
---
# Панель управления NOVUS-OS

**NOVUS-OS** — это автономная (self-hosted) платформа управления инфраструктурой, построенная как чистый Go Control-Plane (`novus-panel` + `novus-id`) в связке с легковесными Go-агентами узлов (`novus-agent`) и временным Go-установщиком (`novus-installer`).

## Ключевые возможности

- **Единая консоль в браузере:** управление узлами Linux, Docker-серверами и игровыми серверами, веб-сайтами за обратным прокси и сертификатами TLS, базами данных PostgreSQL и MariaDB, файлами/VFS/облачными хранилищами, автоматическим резервным копированием с Restore Drill, задачами по расписанию, проверками мониторинга и браузерными терминалами PTY.
- **Корпоративная идентификация (`novus-id`):** автономный провайдер OIDC / OAuth 2.0 с поддержкой RS256, PKCE S256, WebAuthn Passkeys, TOTP 2FA с кодами восстановления, динамического внешнего OIDC SSO с горячей перезагрузкой и самостоятельного управления собственными приложениями OAuth2.
- **Ролевой и ограниченный доступ:** 7 предустановленных системных ролей (`viewer`, `operator`, `server_admin`, `db_manager`, `admin`, `global_admin`, `system_admin`), динамические политики OIM и дополнительное подтверждение MFA (`423 step_up_required`).
- **Эшелонированная защита:** обязательный TLS 1.3 / mTLS gRPC между панелью и агентом, подпись запросов HMAC-SHA256, защита от повторного воспроизведения, аппаратно-привязанное хранилище ключей `master.sealed`, изоляция systemd и отсутствие у арендаторов доступа к секретам хоста.
- **Современный встроенный интерфейс:** SPA/PWA на базе Vue 3.5 / Vite 8 / Tailwind CSS 4.3 со светлой и тёмной темами и локализацией `en`/`ru`/`uk`.

## Требования к среде выполнения

- **ОС сервера:** Ubuntu `22.04`–`26.10` или Debian `12`–`13` (`amd64` / `arm64`)
- **База данных:** PostgreSQL `18` (базы данных Control-Plane `novus_os`, `novus_id`, `novus_sd`); опционально MariaDB `11.4+` для клиентских баз данных
- **Обратный прокси:** Nginx `1.27+` с TLS 1.2/1.3
- **Среда выполнения:** на промышленных хостах не требуются PHP или Node.js (Node.js 26 нужен только на этапе сборки)

Сведения о развёртывании см. в разделе [Начало работы](getting-started/README.md).
