---
id: installer-development
cluster: novus-os
category: installer-installer-development
order: 120
status: active
version: 0.2.4-dev
title: Разработка и релизы установщика
description: 'Руководство для разработчиков по структуре Go-модуля, зависимостям, тестам, рабочим процессам CI/CD, встроенным ресурсам UI и версионированию релизов novus-installer.'
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/installer
source_branch: main
source_path: docs/DEVELOPMENT.md
managed_by: sync_private_docs
---
# Разработка и релизы установщика

Этот документ предназначен для инженеров, сопровождающих и выпускающих `novus-installer`.

## Инструментарий и зависимости

- **Путь модуля:** `github.com/sgc-novus/novus-installer`
- **Директива Go (`go.mod`):** `go 1.26.0` (примечание: `.github/workflows/release.yml` компилирует бинарные файлы релизов с помощью Go `1.27.5`; `.github/workflows/ci.yml` использует `go-version-file: go.mod`).
- **Прямые зависимости:**
  - `github.com/creack/pty v1.1.21` — выполнение шагов установщика через PTY
  - `github.com/gorilla/websocket v1.5.3` — WebSocket-сервер `/api/stream`
- **Примечание о косвенном/транзитивном импорте:** `golang.org/x/crypto v0.62.0` в настоящее время помечен как `// indirect` в `go.mod`, хотя `internal/orchestrator/bootstrap_go.go` импортирует `golang.org/x/crypto/bcrypt` напрямую (`go mod tidy` переводит его в прямые зависимости при обновлении).
- **Ресурсы фронтенда:** в этом репозитории нет конвейера сборки Node/Vite (`web/dist/` встраивается через `web/embed.go`). Авторитетные файлы локалей находятся в `internal/web/locales/{en,ru}.json`.

## Команды локальной проверки

Выполняйте перед отправкой любого pull request:

```bash
gofmt -l .
go vet ./...
go test ./... -count=1 -v
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -trimpath -o /tmp/novus-installer-amd64 ./cmd/installer
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -trimpath -o /tmp/novus-installer-arm64 ./cmd/installer
```

## Обзор набора тестов

Репозиторий содержит **91 тест в 11 файлах `*_test.go`**:

- `internal/orchestrator/` (8 файлов тестов): `audit_rollback_test.go`, `bootstrap_go_test.go`, `commands_render_test.go`, `credential_validation_test.go`, `runner_helpers_test.go`, `runner_pure_test.go`, `security_validation_test.go`, `validate_test.go`.
- `internal/preflight/` (1 файл тестов): `preflight_test.go`.
- `internal/web/` (2 файла тестов): `locales_test.go`, `stream_test.go`.

## Рабочие процессы CI/CD

| Рабочий процесс | Триггер | Действия |
| --- | --- | --- |
| `.github/workflows/ci.yml` | PR и push | `gofmt -l .`, `go vet ./...`, `go test ./... -count=1 -v`, сборка `linux/amd64` и `linux/arm64` |
| `.github/workflows/release.yml` | Теги `v*` и `workflow_dispatch` | Кросс-компиляция статических бинарных файлов с `CGO_ENABLED=0` и подстановкой `Version`, `GitCommit` и `BuildDate` через `-ldflags`, генерация `checksums.txt`, публикация GitHub Release в `SGC-NOVUS/installer` |

## Правила версионирования и журнала изменений

- Синхронизируйте `internal/version/version.go` и `CHANGELOG.md` по SemVer `0.x.y` (формат Keep a Changelog).
- Обновляйте затронутые файлы `docs/*.md` в том же наборе изменений, что и изменения кода.
- Пишите всю документацию на английском языке с использованием нейтральных доменов-заполнителей (`panel.domain.com`, `id.domain.com`, `admin@domain.com`).
- Никогда не добавляйте упоминания об авторстве или генерации ИИ в исходный код, коммиты, журналы изменений, манифесты, примечания к релизам или документацию.
