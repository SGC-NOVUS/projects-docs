---
id: panel-core-technical-index
cluster: novus-os
category: panel-core-panel-core-technical
order: 1
status: active
version: 0.12.1-dev
title: Техническая архитектура и инженерное руководство
description: "Инженерный обзор полностью переписанного на Go бэкенда panel-core, автономного IdP novus-id, встроенных Vue 3.5 SPA, архитектуры безопасности и конвейера сборки."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/technical/README.md
managed_by: sync_private_docs
---
# Техническая архитектура и инженерное руководство

*(Предыдущая русскоязычная техническая сводка архивирована по пути `docs/dev/archive/ru-snapshots/technical_README_ru.md`.)*

## Структура репозитория

- `core-go/` — модуль Go `1.27` (`626` файлов `.go`, `297` файлов `*_test.go`)
  - `cmd/novus-panel`, `cmd/novus-id`, `cmd/audit-go-openapi`, `cmd/novus-import-mounts`
  - `internal/domains/` — 24 доменных пакета
  - `internal/platform/` — конфигурация, PostgreSQL (`pgx/v5`), опциональный MySQL/MariaDB (`go-sql-driver/mysql`), криптография, middleware, логирование
  - `proto/` — зеркалированные gRPC-протоколы агента
  - `web/` — встроенное SPA панели (`core-go/web/dist`)
- `resources/` — фронтенд Vue 3.5 / Vite 8 / Tailwind CSS 4.3 (`128` файлов `.vue`, `173` файла `.ts`/`.js`/`.mjs`), `locales/{en,ru,uk}/` (`5,249` ключей), `emails/` (компилятор `vue-email`)
- `database/migrations_pg/` — 83 активные миграции PostgreSQL 18 (`0001`–`0082`)
- `deploy/` — systemd-юниты, шаблоны Nginx, `migrate-postgres.sh`, `release/build_go_release.sh`
- `docs/` — эталонная документация SSOT на английском языке (данный каталог)

## Ключевые инженерные зависимости (`core-go/go.mod`)

`pgx/v5 v5.13.0`, `go-sql-driver/mysql v1.11.0`, `google.golang.org/grpc v1.85.0`, `protobuf v1.36.12`, `coder/websocket v1.8.15`, `coreos/go-oidc/v3 v3.22.0`, `go-webauthn/webauthn v0.18.2`, `golang-jwt/jwt/v5 v5.4.0`, `robfig/cron/v3 v3.0.1`, `golang.org/x/crypto v0.61.0`, `golang.org/x/net v0.65.0`, `golang.org/x/oauth2 v0.38.0`, `uuid v1.6.0`, `yaml.v3`.

## Базовые гарантии усиления защиты (`2efa192`)

- Ограничение частоты запросов аутентификации на уровне маршрутов и защита от тайминг-атак при входе через фиктивный хеш (dummy-hash).
- Глобальные HTTP-заголовки безопасности и защищенный от SSRF исходящий HTTP-клиент.
- Экранирование шаблонов SQL `LIKE` и функции PostgreSQL с `SECURITY DEFINER` (`0062`, `0069`, `0082`).
- Обновленный пакет `golang.org/x/net v0.65.0`.

## Дополнительное чтение

- [Обзор архитектуры](../architecture/ARCHITECTURE.md)
- [Справочный указатель](../reference/index.md)
- [Быстрый старт разработчика](../QUICK_START.md)
- [Участие в разработке](../CONTRIBUTING.md)
