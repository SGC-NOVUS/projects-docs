---
id: installer-development
cluster: novus-os
category: installer-installer-development
order: 120
status: active
version: 0.2.4-dev
title: Розробка та релізи інсталятора
description: 'Посібник для розробників щодо структури Go-модуля, залежностей, тестів, робочих процесів CI/CD, вбудованих ресурсів UI та версіонування релізів novus-installer.'
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/installer
source_branch: main
source_path: docs/DEVELOPMENT.md
managed_by: sync_private_docs
---
# Розробка та релізи інсталятора

Цей документ призначено для інженерів, які супроводжують і випускають `novus-installer`.

## Інструментарій і залежності

- **Шлях модуля:** `github.com/sgc-novus/novus-installer`
- **Директива Go (`go.mod`):** `go 1.26.0` (примітка: `.github/workflows/release.yml` компілює бінарні файли релізів за допомогою Go `1.27.5`; `.github/workflows/ci.yml` використовує `go-version-file: go.mod`).
- **Прямі залежності:**
  - `github.com/creack/pty v1.1.21` — виконання кроків інсталятора через PTY
  - `github.com/gorilla/websocket v1.5.3` — WebSocket-сервер `/api/stream`
- **Примітка про непрямий/транзитивний імпорт:** `golang.org/x/crypto v0.62.0` наразі позначено як `// indirect` у `go.mod`, хоча `internal/orchestrator/bootstrap_go.go` імпортує `golang.org/x/crypto/bcrypt` напряму (`go mod tidy` переводить його до прямих залежностей під час оновлення).
- **Ресурси фронтенду:** у цьому репозиторії немає конвеєра збірки Node/Vite (`web/dist/` вбудовується через `web/embed.go`). Авторитетні файли локалей розміщено в `internal/web/locales/{en,ru}.json`.

## Команди локальної перевірки

Виконуйте перед надсиланням будь-якого pull request:

```bash
gofmt -l .
go vet ./...
go test ./... -count=1 -v
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -trimpath -o /tmp/novus-installer-amd64 ./cmd/installer
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -trimpath -o /tmp/novus-installer-arm64 ./cmd/installer
```

## Огляд набору тестів

Репозиторій містить **91 тест в 11 файлах `*_test.go`**:

- `internal/orchestrator/` (8 файлів тестів): `audit_rollback_test.go`, `bootstrap_go_test.go`, `commands_render_test.go`, `credential_validation_test.go`, `runner_helpers_test.go`, `runner_pure_test.go`, `security_validation_test.go`, `validate_test.go`.
- `internal/preflight/` (1 файл тестів): `preflight_test.go`.
- `internal/web/` (2 файли тестів): `locales_test.go`, `stream_test.go`.

## Робочі процеси CI/CD

| Робочий процес | Тригер | Дії |
| --- | --- | --- |
| `.github/workflows/ci.yml` | PR і push | `gofmt -l .`, `go vet ./...`, `go test ./... -count=1 -v`, збірка `linux/amd64` і `linux/arm64` |
| `.github/workflows/release.yml` | Теги `v*` і `workflow_dispatch` | Крос-компіляція статичних бінарних файлів із `CGO_ENABLED=0` та підставленням `Version`, `GitCommit` і `BuildDate` через `-ldflags`, генерація `checksums.txt`, публікація GitHub Release у `SGC-NOVUS/installer` |

## Правила версіонування та журналу змін

- Синхронізуйте `internal/version/version.go` і `CHANGELOG.md` за SemVer `0.x.y` (формат Keep a Changelog).
- Оновлюйте зачеплені файли `docs/*.md` у тому самому наборі змін, що й зміни коду.
- Пишіть усю документацію англійською мовою з використанням нейтральних доменів-заповнювачів (`panel.domain.com`, `id.domain.com`, `admin@domain.com`).
- Ніколи не додавайте згадок про авторство чи генерацію ШІ у вихідний код, коміти, журнали змін, маніфести, примітки до релізів або документацію.
