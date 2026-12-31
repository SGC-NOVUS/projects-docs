---
id: panel-core-technical-index
cluster: novus-os
category: panel-core-panel-core-technical
order: 1
status: active
version: 0.12.1-dev
title: Технічна архітектура та інженерний посібник
description: "Інженерний огляд бекенду panel-core, повністю написаного на Go, автономного IdP novus-id, вбудованих Vue 3.5 SPA, стану безпеки та конвеєра збірки."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/technical/README.md
managed_by: sync_private_docs
---
# Технічна архітектура та інженерний посібник

*(Попереднє російськомовне технічне зведення архівовано за шляхом `docs/dev/archive/ru-snapshots/technical_README_ru.md`.)*

## Структура репозиторію

- `core-go/` — модуль Go `1.27` (`626` файлів `.go`, `297` файлів `*_test.go`)
  - `cmd/novus-panel`, `cmd/novus-id`, `cmd/audit-go-openapi`, `cmd/novus-import-mounts`
  - `internal/domains/` — 24 доменні пакети
  - `internal/platform/` — конфігурація, PostgreSQL (`pgx/v5`), опціональний MySQL/MariaDB (`go-sql-driver/mysql`), криптографія, middleware, логування
  - `proto/` — дзеркалені gRPC-протоколи агента
  - `web/` — вбудоване SPA панелі (`core-go/web/dist`)
- `resources/` — фронтенд Vue 3.5 / Vite 8 / Tailwind CSS 4.3 (`128` файлів `.vue`, `173` файли `.ts`/`.js`/`.mjs`), `locales/{en,ru,uk}/` (`5,249` ключів), `emails/` (компілятор `vue-email`)
- `database/migrations_pg/` — 83 активні міграції PostgreSQL 18 (`0001`–`0082`)
- `deploy/` — systemd-юніти, шаблони Nginx, `migrate-postgres.sh`, `release/build_go_release.sh`
- `docs/` — еталонна документація SSOT англійською мовою (цей каталог)

## Ключові інженерні залежності (`core-go/go.mod`)

`pgx/v5 v5.13.0`, `go-sql-driver/mysql v1.11.0`, `google.golang.org/grpc v1.85.0`, `protobuf v1.36.12`, `coder/websocket v1.8.15`, `coreos/go-oidc/v3 v3.22.0`, `go-webauthn/webauthn v0.18.2`, `golang-jwt/jwt/v5 v5.4.0`, `robfig/cron/v3 v3.0.1`, `golang.org/x/crypto v0.61.0`, `golang.org/x/net v0.65.0`, `golang.org/x/oauth2 v0.38.0`, `uuid v1.6.0`, `yaml.v3`.

## Базові гарантії посилення захисту (`2efa192`)

- Обмеження частоти запитів автентифікації на рівні маршрутів та захист від таймінг-атак під час входу через фіктивний хеш (dummy-hash).
- Глобальні HTTP-заголовки безпеки та захищений від SSRF вихідний HTTP-клієнт.
- Екранування шаблонів SQL `LIKE` та функції PostgreSQL із `SECURITY DEFINER` (`0062`, `0069`, `0082`).
- Оновлений пакет `golang.org/x/net v0.65.0`.

## Подальше читання

- [Огляд архітектури](../architecture/ARCHITECTURE.md)
- [Довідковий покажчик](../reference/index.md)
- [Швидкий старт розробника](../QUICK_START.md)
- [Участь у розробці](../CONTRIBUTING.md)
