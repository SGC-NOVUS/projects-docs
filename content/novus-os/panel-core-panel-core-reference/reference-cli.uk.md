---
id: panel-core-cli-reference
cluster: novus-os
category: panel-core-panel-core-reference
order: 10
status: active
version: 0.12.1-dev
title: Довідник CLI (novus-panel та novus-id)
description: Усі прапорці командного рядка та адміністративні підкоманди, що надаються Go-бінарними файлами novus-panel і novus-id.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/reference/cli.md
managed_by: sync_private_docs
---
# Довідник CLI (`novus-panel` та `novus-id`)

Перевірено безпосередньо за вихідними файлами `core-go/cmd/novus-panel/main.go` та `core-go/cmd/novus-id/main.go`.

Під час виклику адміністративних команд у промисловому середовищі запускайте їх від імені користувача-власника служби (`novus` або `novus_id`) із завантаженим середовищем служби, щоб секрети залишалися ізольованими.

## `novus-panel` (`/usr/local/bin/novus-panel`)

| Команда / прапорець | Опис | Код виходу / примітки |
| --- | --- | --- |
| *(без аргументів)* | Запускає HTTP/WebSocket-сервер панелі в непромисловому режимі (за замовчуванням `:8081`) | Працює до отримання `SIGINT`/`SIGTERM` |
| `--production` | Запускає сервер панелі з увімкненими суворими промисловими перевірками | Використовується службою `novus-panel.service` |
| `--version` | Виводить `novus-panel <releaseVersion>` (або `dev`, якщо не задано) | Завершується з кодом `0` |
| `--check` | Перевіряє конфігурацію та залежності без прив'язки до HTTP-порту | Ненульовий код виходу за помилки конфігурації |
| `--check-production-config <listen-addr> [local-peer]` | Перевіряє промислову конфігурацію та звіряє `NOVUS_PANEL_HTTP_ADDR == <listen-addr>` | Необов'язковий режим `local-peer` |
| `bootstrap-passkey <identity-nid>` | Реєструє перший Go WebAuthn Passkey для ідентичності (читає JSON зі `stdin`, записує результат у `stdout`) | Потрібно перед підвищенням/використанням `system_admin` |
| `audit-oim-cutover` | Перевіряє готовність переходу на політику OIM | Код виходу `3`, якщо заблоковано |
| `audit-node-credentials` | Перевіряє стан шифрування облікових даних вузлів | Код виходу `3`, якщо заблоковано |
| `seal-node-grpc-secrets --apply` | Шифрує/запечатує майстер-секрети gRPC вузлів за допомогою `node.kek` | Виконується `novus-installer` на кроці 14 |
| `seal-node-legacy-keys --apply` | Запечатує застарілі ключі вузлів за допомогою `node.kek` | Одноразова утиліта міграції |
| `restore-node-legacy-keys --apply` | Відновлює застарілі ключі вузлів із запечатаного сховища | Утиліта відкату |
| `rotate-master-key [flags]` | Виконує ротацію запечатаного майстер-ключа Control-Plane (`master.sealed`) | Спершу зробіть резервну копію поза хостом |
| `branding-seed [flags]` | Заповнює конфігурацію брендингу за замовчуванням у PostgreSQL | Ідемпотентна команда |
| `seed-ref-options [--force]` | Заповнює довідкові параметри каталогу | Виконується `novus-installer` на кроці 14 |

### Допоміжні бінарні файли (`core-go/cmd/`)

| Бінарний файл | Використання | Призначення |
| --- | --- | --- |
| `audit-go-openapi` | `go run ./cmd/audit-go-openapi -strict` | Перевіряє відповідність реєстрацій маршрутів Go файлу `docs/api-reference/openapi_3.1.yaml` та блокує відкладені шляхи `bots`/`loader`/`matrices` |
| `novus-import-mounts` | Використовує `NOVUS_MOUNT_IMPORT_POSTGRES_DSN` | Імпортує записи точок монтування сховища в PostgreSQL |

## `novus-id` (`/usr/local/bin/novus-id`)

> **Вимога до бази даних:** `NOVUS_ID_HTTP_ADDR` має бути **loopback**-адресою `ip:port` (за замовчуванням `127.0.0.1:18086`), а `NOVUS_ID_POSTGRES_DSN` має вказувати на базу даних `novus_id`.

| Команда / прапорець | Опис | Примітки |
| --- | --- | --- |
| *(без аргументів)* | Запускає автономний HTTP-сервер OIDC IdP | Використовується службою `novus-id.service` |
| `--check` | Перевіряє вбудовані шаблони, збірку SPA, loopback-адресу та DSN `novus_id` | Використовується в `ExecStartPre` служби `novus-id.service` |
| `audit-legacy-cutover` | Виводить статус переходу зі старого IdP | Перевірка лише для читання |
| `import-panel-totp [--apply]` | Попередній перегляд (або застосування з `--apply`) імпорту секретів TOTP панелі до `novus_id` | Використовує `NOVUS_ID_LEGACY_TOTP_SECRET_FILE` |
| `recover-panel-password <nid>` | Інтерактивне відновлення пароля через термінал для `<nid>` (наприклад, `NID-0000000`) | **Потрібен локальний Unix-сокет `/var/run/postgresql:5432`** |
| `set-legacy-password <nid>` | Інтерактивно задає застарілий хеш пароля для `<nid>` | Потрібен локальний Unix-сокет `/var/run/postgresql:5432` |
| `client-register <id> <redirect-uri>` | Реєструє клієнта OIDC і виводить його згенерований секрет | Одноразове виведення секрету |
| `client-rotate <id> <redirect-uri>` | Виконує ротацію секрета клієнта OIDC і оновлює redirect URI | Робить попередній секрет недійсним |
