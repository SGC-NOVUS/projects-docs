---
id: panel-core-cli-reference
cluster: novus-os
category: panel-core-panel-core-reference
order: 10
status: active
version: 0.12.1-dev
title: Справочник CLI (novus-panel и novus-id)
description: Все флаги командной строки и административные подкоманды, предоставляемые Go-бинарными файлами novus-panel и novus-id.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/reference/cli.md
managed_by: sync_private_docs
---
# Справочник CLI (`novus-panel` и `novus-id`)

Проверено непосредственно по исходным файлам `core-go/cmd/novus-panel/main.go` и `core-go/cmd/novus-id/main.go`.

При вызове административных команд в промышленной среде запускайте их от имени пользователя-владельца службы (`novus` или `novus_id`) с загруженным окружением службы, чтобы секреты оставались изолированными.

## `novus-panel` (`/usr/local/bin/novus-panel`)

| Команда / флаг | Описание | Код выхода / примечания |
| --- | --- | --- |
| *(без аргументов)* | Запускает HTTP/WebSocket-сервер панели в непромышленном режиме (по умолчанию `:8081`) | Работает до получения `SIGINT`/`SIGTERM` |
| `--production` | Запускает сервер панели с включёнными строгими промышленными проверками | Используется службой `novus-panel.service` |
| `--version` | Выводит `novus-panel <releaseVersion>` (или `dev`, если не задано) | Завершается с кодом `0` |
| `--check` | Проверяет конфигурацию и зависимости без привязки к HTTP-порту | Ненулевой код выхода при ошибке конфигурации |
| `--check-production-config <listen-addr> [local-peer]` | Проверяет промышленную конфигурацию и сверяет `NOVUS_PANEL_HTTP_ADDR == <listen-addr>` | Необязательный режим `local-peer` |
| `bootstrap-passkey <identity-nid>` | Регистрирует первый Go WebAuthn Passkey для идентификатора (читает JSON из `stdin`, записывает результат в `stdout`) | Требуется перед повышением/использованием `system_admin` |
| `audit-oim-cutover` | Проверяет готовность перехода на политику OIM | Код выхода `3`, если заблокировано |
| `audit-node-credentials` | Проверяет состояние шифрования учётных данных узлов | Код выхода `3`, если заблокировано |
| `seal-node-grpc-secrets --apply` | Шифрует/запечатывает мастер-секреты gRPC узлов с помощью `node.kek` | Выполняется `novus-installer` на шаге 14 |
| `seal-node-legacy-keys --apply` | Запечатывает устаревшие ключи узлов с помощью `node.kek` | Одноразовая утилита миграции |
| `restore-node-legacy-keys --apply` | Восстанавливает устаревшие ключи узлов из запечатанного хранилища | Утилита отката |
| `rotate-master-key [flags]` | Выполняет ротацию запечатанного мастер-ключа Control-Plane (`master.sealed`) | Сначала выполните резервное копирование вне хоста |
| `branding-seed [flags]` | Заполняет конфигурацию брендинга по умолчанию в PostgreSQL | Идемпотентная команда |
| `seed-ref-options [--force]` | Заполняет справочные параметры каталога | Выполняется `novus-installer` на шаге 14 |

### Вспомогательные бинарные файлы (`core-go/cmd/`)

| Бинарный файл | Использование | Назначение |
| --- | --- | --- |
| `audit-go-openapi` | `go run ./cmd/audit-go-openapi -strict` | Проверяет соответствие регистраций маршрутов Go файлу `docs/api-reference/openapi_3.1.yaml` и блокирует отложенные пути `bots`/`loader`/`matrices` |
| `novus-import-mounts` | Использует `NOVUS_MOUNT_IMPORT_POSTGRES_DSN` | Импортирует записи точек монтирования хранилища в PostgreSQL |

## `novus-id` (`/usr/local/bin/novus-id`)

> **Требование к базе данных:** `NOVUS_ID_HTTP_ADDR` должен быть **loopback**-адресом `ip:port` (по умолчанию `127.0.0.1:18086`), а `NOVUS_ID_POSTGRES_DSN` должен указывать на базу данных `novus_id`.

| Команда / флаг | Описание | Примечания |
| --- | --- | --- |
| *(без аргументов)* | Запускает автономный HTTP-сервер OIDC IdP | Используется службой `novus-id.service` |
| `--check` | Проверяет встроенные шаблоны, сборку SPA, loopback-адрес и DSN `novus_id` | Используется в `ExecStartPre` службы `novus-id.service` |
| `audit-legacy-cutover` | Выводит статус перехода со старого IdP | Проверка только для чтения |
| `import-panel-totp [--apply]` | Предварительный просмотр (или применение с `--apply`) импорта секретов TOTP панели в `novus_id` | Использует `NOVUS_ID_LEGACY_TOTP_SECRET_FILE` |
| `recover-panel-password <nid>` | Интерактивное восстановление пароля через терминал для `<nid>` (например, `NID-0000000`) | **Требуется локальный Unix-сокет `/var/run/postgresql:5432`** |
| `set-legacy-password <nid>` | Интерактивно задаёт устаревший хеш пароля для `<nid>` | Требуется локальный Unix-сокет `/var/run/postgresql:5432` |
| `client-register <id> <redirect-uri>` | Регистрирует клиента OIDC и выводит его сгенерированный секрет | Одноразовый вывод секрета |
| `client-rotate <id> <redirect-uri>` | Выполняет ротацию секрета клиента OIDC и обновляет redirect URI | Делает предыдущий секрет недействительным |
