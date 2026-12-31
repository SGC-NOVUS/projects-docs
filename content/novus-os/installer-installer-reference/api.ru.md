---
id: installer-api
cluster: novus-os
category: installer-installer-reference
order: 60
status: active
version: 0.2.4-dev
title: HTTP- и WebSocket-API установщика
description: Точный контракт временных конечных точек веб-сервера, предоставляемых
  novus-installer, включая аутентификацию по cookie, поля SetupRequest, кадры
  WebSocket и ключи провайдеров интеграций.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/installer
source_branch: main
source_path: docs/API.md
managed_by: sync_private_docs
---
# HTTP- и WebSocket-API установщика

Встроенный сервер в `internal/web/` реализует минимальный временный протокол установки. Он **не** является постоянным API панели и не настраивает заголовки CORS.

## Модель аутентификации

| Маршрут | Требуемая аутентификация | Поведение |
| --- | --- | --- |
| `GET /favicon.ico` | Нет | Отдаёт встроенную иконку PNG (`Cache-Control: public, max-age=3600`) |
| `GET /logo.png` | Нет | Отдаёт встроенный логотип PNG (`Cache-Control: public, max-age=3600`) |
| `GET /` (и `/index.html`) | Параметр запроса `?token=<token>` **или** cookie `novus_installer_token` | Проверяет 32-символьный шестнадцатеричный токен процесса; устанавливает cookie `novus_installer_token=<token>; HttpOnly; SameSite=Strict; Max-Age=3600` (без атрибута `Secure`). Подставляет согласованную локаль (`?lang` > cookie `novus_installer_lang` > заголовок `Accept-Language` по RFC 7231) в `<html lang="...">`. |
| `GET /api/locales/{lang}` | Только cookie | Отдаёт встроенный JSON локали (`en` или `ru`, нормализуя теги вроде `en-US` → `en`). Устанавливает `Content-Language`. |
| `GET /api/stream` | Только cookie | Обновляет соединение до WebSocket (`CheckOrigin`: разрешает пустой `Origin` или тот же `Host`). Отправляет ping каждые `25s`, таймаут чтения `60s`, исходящая очередь `256` кадров, при подключении повторно отправляет последнее сообщение о статусе. |
| `POST /api/setup` | Только cookie | Декодирует JSON с `DisallowUnknownFields()`, проверяет входные данные и запускает асинхронный процесс установки. |

Недействительные или отсутствующие токены возвращают `401 Unauthorized`.

## `POST /api/setup`

### Ответы

| HTTP-статус | Полезная нагрузка | Условие |
| --- | --- | --- |
| `200 OK` | `{"status":"installing"}` | Исполнитель запущен — **также возвращается, если установка уже выполняется (`ErrAlreadyRunning`)** |
| `400 Bad Request` | `{"status":"invalid_request","error":"..."}` | Некорректный JSON или неизвестное поле (`DisallowUnknownFields()`) |
| `422 Unprocessable Entity` | `{"status":"validation_failed","error":"..."}` | Запрос не прошёл `SetupRequest.Validate()` |
| `500 Internal Server Error` | `{"status":"error","error":"..."}` | Непредвиденный сбой запуска исполнителя |

### Ключевые поля `SetupRequest`

| Группа | Поля | Примечания / Значения по умолчанию |
| --- | --- | --- |
| **Режим** | `InstallMode` | `"fresh"` (поддерживается) или `"restore"` (упирается в удалённый шаг 16) |
| **Домен и TLS** | `Domain`, `SSLMode`, `AdminEmail`, `CloudflareAPIToken`, `CustomCertificate`, `CustomPrivateKey` | `SSLMode`: `letsencrypt`, `cloudflare`, `custom`, `none`. IP-хосты понижаются до `none`, если не выбран `custom`. |
| **Администратор** | `AdminUsername`, `AdminEmail`, `AdminPassword` | Пароль проверяется на сервере (`>= 12` символов, 3 из 4 классов; интерфейс требует 5/5). Создаётся как `NID-0000000` с ролью `global_admin`. |
| **База данных** | `DBMode`, `DBHost`, `DBPort`, `DBUser`, `DBPassword`, `DBSSLMode`, `DBPanelPassword`, `DBNameOS`, `DBNameID`, `DBNameSD` | `DBMode`: `local` (по умолчанию) или `external`. Порт по умолчанию `5432`; имена БД по умолчанию `novus_os`, `novus_id`, `novus_sd`. |
| **Мастер-ключ** | `MasterKeyMode`, `MasterKey`, `MasterKeyBackend` | Бэкенды: `tier1_hybrid_auto_unseal` (по умолчанию, рабочий), `tier2_cloudflare_zero_disk_kms` (падает на шаге 16), `tier3_tpm2_hardware_sealing` (логика TPM отсутствует). |
| **Авторизация релизов** | `GitHubPAT` (или псевдоним `github_pat`) | Отправляется как `Authorization: token ...` только если URL релиза панели содержит `api.github.com`. Примечание: `Validate()` проверяет `GitHubPAT` до того, как `resolveGitHubPAT()` объединяет `github_pat`. |
| **Интеграции** | `Integrations` (map) и поля Security Entrance | **Избегайте на `v0.2.4-dev`:** непустые значения запускают шаг 16 (`legacy_php_bootstrap_removed`). |

### Ключи провайдеров интеграций (каталог интерфейса)

Мастер определяет **11** слотов провайдеров (в настоящее время доступны только после установки из-за шага 16):

`cloudflare`, `steam`, `telegram`, `discord_notifications`, `discord`, `google`, `github`, `github_cli`, `gemini`, `smtp`, `novus_agent`.

## `GET /api/stream` (протокол WebSocket)

Через `/api/stream` передаются два типа кадров:

1. **Текстовые кадры (JSON-сообщения статуса):**

```json
{"type":"step","text":"[4/18] Stack packages & system users"}
{"type":"error","text":"step_failed: ..."}
{"type":"finish","text":"Installation complete","url":"https://panel.domain.com"}
```

2. **Бинарные кадры:** необработанные байты stdout/stderr из PTY `bash -lc`. **Серверное маскирование секретов** для бинарных кадров отсутствует.

Поддерживайте активность соединения, отвечая на стандартные кадры WebSocket ping (интервал `25s`).
