---
id: panel-core-quick-start
cluster: novus-os
category: panel-core-panel-core-general
order: 15
status: active
version: 0.12.1-dev
title: "Швидкий старт для розробника та локального запуску"
description: "Збирання, тестування, перевірка та локальний запуск Go Control-Plane panel-core, автономного IdP novus-id, шаблонів листів і фронтенду Vue 3.5."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/QUICK_START.md
managed_by: sync_private_docs
---
# Швидкий старт для розробника та локального запуску

Цей посібник замінює застарілі інструкції для PHP/Composer. `panel-core` збирає два Go-бінарники (`novus-panel` і `novus-id`) із вбудованими SPA на Vue 3.5.

## Передумови

- **Go:** `1.27` (`core-go/go.mod`; у релізному CI використовується `1.27.5`)
- **Node.js / npm:** Node `>=26.1.0 <27`, npm `>=11.13.0 <12` (лише під час збирання; на продакшн-хостах не потрібен)
- **PostgreSQL:** `18.x` (бази даних `novus_os`, `novus_id`, `novus_sd`)
- **Необов'язково:** `garble@v0.18.0` для обфускованих продакшн-збірок `novus-panel`

## 1. Встановлення залежностей фронтенду та збирання ресурсів

```bash
npm ci
npm run emails:compile   # compiles resources/emails/ into Go templates
npm run build            # builds Vue 3.5 / Vite 8 / Tailwind 4.3 bundle
```

Переконайтеся, що маніфест SPA `novus-id` існує за шляхом `core-go/internal/domains/novusid/web/dist/.vite/manifest.json`.

## 2. Застосування міграцій PostgreSQL

```bash
export NOVUS_POSTGRES_DSN="postgres://novus_panel@127.0.0.1:5432/novus_os?sslmode=disable"
export NOVUS_ID_POSTGRES_DSN="postgres://novus_id@127.0.0.1:5432/novus_id?sslmode=disable"
export NOVUS_SD_POSTGRES_DSN="postgres://novus_panel@127.0.0.1:5432/novus_sd?sslmode=disable"
export NOVUS_PG_MIGRATIONS_DIR="$(pwd)/database/migrations_pg"

bash deploy/migrate-postgres.sh
```

*(Примітка: `database/migrations_pg/` містить 83 SQL-файли `0001`–`0082`, включно з двома файлами зі спільним префіксом `0024_`: `0024_novus_os_vfs_upload_sessions_pg18.sql` і `0024_panel_backup_artifacts_pg18.sql`.)*

## 3. Перевірка та тести Go

```bash
cd core-go
go test ./... -count=1
go vet ./...
go run ./cmd/audit-go-openapi -strict
```

## 4. Збирання та запуск бінарних файлів

```bash
cd core-go
go build -o /tmp/novus-panel ./cmd/novus-panel
go build -o /tmp/novus-id ./cmd/novus-id

# Config sanity checks
/tmp/novus-id --check
/tmp/novus-panel --check
```

Типові адреси прив'язки для непродакшн-середовищ:
- `novus-panel`: `:8081` (продакшн-шаблон використовує `127.0.0.1:18080`; `novus-installer` налаштовує `127.0.0.1:18087`)
- `novus-id`: `127.0.0.1:18086` (має бути loopback)

## 5. Збирання продакшн-релізу

Продакшн-архіви (`novus-panel-go-linux-{amd64,arm64}.tar.gz`) збираються через `deploy/release/build_go_release.sh`, який компілює шаблони листів, збирає SPA панелі в `core-go/web/dist`, перевіряє SPA `novus-id`, збирає обфускований із `garble` бінарник `novus-panel` і стандартний `novus-id`, а також упаковує `deploy/` + `database/migrations_pg/`.
