---
id: panel-core-quick-start
cluster: novus-os
category: panel-core-panel-core-general
order: 15
status: active
version: 0.12.1-dev
title: "Быстрый старт для разработчика и локального запуска"
description: "Сборка, тестирование, проверка и локальный запуск Go Control-Plane panel-core, автономного IdP novus-id, шаблонов писем и фронтенда Vue 3.5."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/QUICK_START.md
managed_by: sync_private_docs
---
# Быстрый старт для разработчика и локального запуска

Это руководство заменяет устаревшие инструкции для PHP/Composer. `panel-core` собирает два Go-бинарника (`novus-panel` и `novus-id`) со встроенными SPA на Vue 3.5.

## Предварительные требования

- **Go:** `1.27` (`core-go/go.mod`; в релизном CI используется `1.27.5`)
- **Node.js / npm:** Node `>=26.1.0 <27`, npm `>=11.13.0 <12` (только во время сборки; на продакшн-хостах не требуется)
- **PostgreSQL:** `18.x` (базы данных `novus_os`, `novus_id`, `novus_sd`)
- **Необязательно:** `garble@v0.18.0` для обфусцированных продакшн-сборок `novus-panel`

## 1. Установка зависимостей фронтенда и сборка ресурсов

```bash
npm ci
npm run emails:compile   # compiles resources/emails/ into Go templates
npm run build            # builds Vue 3.5 / Vite 8 / Tailwind 4.3 bundle
```

Убедитесь, что манифест SPA `novus-id` существует по пути `core-go/internal/domains/novusid/web/dist/.vite/manifest.json`.

## 2. Применение миграций PostgreSQL

```bash
export NOVUS_POSTGRES_DSN="postgres://novus_panel@127.0.0.1:5432/novus_os?sslmode=disable"
export NOVUS_ID_POSTGRES_DSN="postgres://novus_id@127.0.0.1:5432/novus_id?sslmode=disable"
export NOVUS_SD_POSTGRES_DSN="postgres://novus_panel@127.0.0.1:5432/novus_sd?sslmode=disable"
export NOVUS_PG_MIGRATIONS_DIR="$(pwd)/database/migrations_pg"

bash deploy/migrate-postgres.sh
```

*(Примечание: `database/migrations_pg/` содержит 83 SQL-файла `0001`–`0082`, включая два файла с общим префиксом `0024_`: `0024_novus_os_vfs_upload_sessions_pg18.sql` и `0024_panel_backup_artifacts_pg18.sql`.)*

## 3. Проверка и тесты Go

```bash
cd core-go
go test ./... -count=1
go vet ./...
go run ./cmd/audit-go-openapi -strict
```

## 4. Сборка и запуск бинарных файлов

```bash
cd core-go
go build -o /tmp/novus-panel ./cmd/novus-panel
go build -o /tmp/novus-id ./cmd/novus-id

# Config sanity checks
/tmp/novus-id --check
/tmp/novus-panel --check
```

Адреса привязки по умолчанию для непродакшн-окружений:
- `novus-panel`: `:8081` (продакшн-шаблон использует `127.0.0.1:18080`; `novus-installer` настраивает `127.0.0.1:18087`)
- `novus-id`: `127.0.0.1:18086` (должен быть loopback)

## 5. Сборка продакшн-релиза

Продакшн-архивы (`novus-panel-go-linux-{amd64,arm64}.tar.gz`) собираются через `deploy/release/build_go_release.sh`, который компилирует шаблоны писем, собирает SPA панели в `core-go/web/dist`, проверяет SPA `novus-id`, собирает обфусцированный с `garble` бинарник `novus-panel` и стандартный `novus-id`, а также упаковывает `deploy/` + `database/migrations_pg/`.
