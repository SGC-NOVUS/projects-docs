---
id: installer-api
cluster: novus-os
category: installer-installer-reference
order: 60
status: active
version: 0.2.4-dev
title: HTTP- та WebSocket-API інсталятора
description: Точний контракт тимчасових кінцевих точок вебсервера, що надаються
  novus-installer, включно з автентифікацією за cookie, полями SetupRequest, кадрами
  WebSocket і ключами провайдерів інтеграцій.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/installer
source_branch: main
source_path: docs/API.md
managed_by: sync_private_docs
---
# HTTP- та WebSocket-API інсталятора

Вбудований сервер в `internal/web/` реалізує мінімальний тимчасовий протокол встановлення. Він **не** є постійним API панелі та не налаштовує заголовки CORS.

## Модель автентифікації

| Маршрут | Потрібна автентифікація | Поведінка |
| --- | --- | --- |
| `GET /favicon.ico` | Немає | Віддає вбудовану іконку PNG (`Cache-Control: public, max-age=3600`) |
| `GET /logo.png` | Немає | Віддає вбудований логотип PNG (`Cache-Control: public, max-age=3600`) |
| `GET /` (та `/index.html`) | Параметр запиту `?token=<token>` **або** cookie `novus_installer_token` | Перевіряє 32-символьний шістнадцятковий токен процесу; встановлює cookie `novus_installer_token=<token>; HttpOnly; SameSite=Strict; Max-Age=3600` (без атрибута `Secure`). Підставляє узгоджену локаль (`?lang` > cookie `novus_installer_lang` > заголовок `Accept-Language` за RFC 7231) у `<html lang="...">`. |
| `GET /api/locales/{lang}` | Лише cookie | Віддає вбудований JSON локалі (`en` або `ru`, нормалізуючи теги на кшталт `en-US` → `en`). Встановлює `Content-Language`. |
| `GET /api/stream` | Лише cookie | Оновлює з'єднання до WebSocket (`CheckOrigin`: дозволяє порожній `Origin` або той самий `Host`). Надсилає ping кожні `25s`, таймаут читання `60s`, вихідна черга `256` кадрів, під час підключення повторно надсилає останнє повідомлення про статус. |
| `POST /api/setup` | Лише cookie | Декодує JSON із `DisallowUnknownFields()`, перевіряє вхідні дані та запускає асинхронний процес встановлення. |

Недійсні або відсутні токени повертають `401 Unauthorized`.

## `POST /api/setup`

### Відповіді

| HTTP-статус | Корисне навантаження | Умова |
| --- | --- | --- |
| `200 OK` | `{"status":"installing"}` | Виконавець запущений — **також повертається, якщо встановлення вже виконується (`ErrAlreadyRunning`)** |
| `400 Bad Request` | `{"status":"invalid_request","error":"..."}` | Некоректний JSON або невідоме поле (`DisallowUnknownFields()`) |
| `422 Unprocessable Entity` | `{"status":"validation_failed","error":"..."}` | Запит не пройшов `SetupRequest.Validate()` |
| `500 Internal Server Error` | `{"status":"error","error":"..."}` | Непередбачуваний збій запуску виконавця |

### Ключові поля `SetupRequest`

| Група | Поля | Примітки / Значення за замовчуванням |
| --- | --- | --- |
| **Режим** | `InstallMode` | `"fresh"` (підтримується) або `"restore"` (натрапляє на видалений крок 16) |
| **Домен і TLS** | `Domain`, `SSLMode`, `AdminEmail`, `CloudflareAPIToken`, `CustomCertificate`, `CustomPrivateKey` | `SSLMode`: `letsencrypt`, `cloudflare`, `custom`, `none`. IP-хости знижуються до `none`, якщо не вибрано `custom`. |
| **Адміністратор** | `AdminUsername`, `AdminEmail`, `AdminPassword` | Пароль перевіряється на сервері (`>= 12` символів, 3 із 4 класів; інтерфейс вимагає 5/5). Створюється як `NID-0000000` із роллю `global_admin`. |
| **База даних** | `DBMode`, `DBHost`, `DBPort`, `DBUser`, `DBPassword`, `DBSSLMode`, `DBPanelPassword`, `DBNameOS`, `DBNameID`, `DBNameSD` | `DBMode`: `local` (за замовчуванням) або `external`. Порт за замовчуванням `5432`; імена БД за замовчуванням `novus_os`, `novus_id`, `novus_sd`. |
| **Майстер-ключ** | `MasterKeyMode`, `MasterKey`, `MasterKeyBackend` | Бекенди: `tier1_hybrid_auto_unseal` (за замовчуванням, робочий), `tier2_cloudflare_zero_disk_kms` (зазнає збою на кроці 16), `tier3_tpm2_hardware_sealing` (логіка TPM відсутня). |
| **Авторизація релізів** | `GitHubPAT` (або псевдонім `github_pat`) | Надсилається як `Authorization: token ...` лише якщо URL релізу панелі містить `api.github.com`. Примітка: `Validate()` перевіряє `GitHubPAT` до того, як `resolveGitHubPAT()` об'єднує `github_pat`. |
| **Інтеграції** | `Integrations` (map) і поля Security Entrance | **Уникайте на `v0.2.4-dev`:** непорожні значення запускають крок 16 (`legacy_php_bootstrap_removed`). |

### Ключі провайдерів інтеграцій (каталог інтерфейсу)

Майстер визначає **11** слотів провайдерів (наразі доступні лише після встановлення через крок 16):

`cloudflare`, `steam`, `telegram`, `discord_notifications`, `discord`, `google`, `github`, `github_cli`, `gemini`, `smtp`, `novus_agent`.

## `GET /api/stream` (протокол WebSocket)

Через `/api/stream` передаються два типи кадрів:

1. **Текстові кадри (JSON-повідомлення статусу):**

```json
{"type":"step","text":"[4/18] Stack packages & system users"}
{"type":"error","text":"step_failed: ..."}
{"type":"finish","text":"Installation complete","url":"https://panel.domain.com"}
```

2. **Бінарні кадри:** необроблені байти stdout/stderr із PTY `bash -lc`. **Серверне маскування секретів** для бінарних кадрів відсутнє.

Підтримуйте активність з'єднання, відповідаючи на стандартні кадри WebSocket ping (інтервал `25s`).
