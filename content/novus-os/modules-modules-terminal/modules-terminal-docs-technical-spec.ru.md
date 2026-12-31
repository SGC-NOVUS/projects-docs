---
id: module-terminal-technical-spec
cluster: novus-os
category: modules-modules-terminal
order: 50
status: active
version: 1.0.0
title: Терминал PTY и просмотрщик логов — техническая спецификация
description: Подтверждённый контракт манифеста, владение Go-доменами, полный реестр файлов, карта эндпоинтов OpenAPI 3.1 и статус подписи релизов для модуля terminal.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/terminal/docs/technical-spec.md
managed_by: sync_private_docs
---
# Терминал PTY и просмотрщик логов — техническая спецификация

## 1. Паритет манифеста и реестра

| Поле | Значение |
| --- | --- |
| **ID / Slug** | `terminal` |
| **Версия (`module.json` на диске)** | `1.0.0` |
| **Версия (`registry/index.json`)** | `1.0.0` |
| **Категория / ядро** | `core` / `is_core=true` |
| **Режим рантайма** | `plugin` |
| **Контракт платформы** | `panel-agent-api@1.0.0` |
| **Класс провайдера (устаревший манифест)** | `Novus\Modules\Terminal\ServiceProvider` |
| **Совместимость (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(устаревшее PHP-поле — рабочий рантайм использует Go `1.27`)* |
| **Доступность установки при настройке** | `false`  |
| **Слот UI** | Боковая панель (`route: /terminal`, `icon: terminal`, `order: 15`, `label: sidebar.terminal`) |
| **Зависимости** | Нет |
| **Артефакты релиза (`releases/terminal/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Владение Go Control-Plane (`panel-core`)

- **Статус:** Активен (Go Control-Plane)
- **Go-домен(ы):** `internal/domains/terminal` (8 Go-файлов, 2 маршрута mux, вкл. WS) + `internal/domains/runtime` (3 маршрута `/api/terminal/*`)
- **Срез OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **4 пути**, **4 операции**

## 3. Объявленные разрешения

- `platform.terminal.connect`

## 4. Подтверждённый реестр исходных файлов

### `src/Backend/` (3 файла)

- `Controllers/TerminalController.php`
- `Routes/api_terminal.php`
- `Services/Terminal/LogViewerService.php`

### `src/Frontend/` (3 файла)

- `Terminal/routes.ts`
- `Terminal/style.css`
- `Terminal/views/TerminalIndex.vue`

### `database/` (0 файлов)

*(нет)*

### `tests/` (0 файлов)

*(нет)*

### `src/Agent/` (0 файлов)

*(нет)*

## 5. Матрица активных эндпоинтов OpenAPI 3.1

| Метод(ы) | Путь | Описание |
| --- | --- | --- |
| `POST` | `/api/instances/{nid}/pty-ticket` | Выпустить одноразовый тикет консоли контейнера |
| `GET` | `/api/terminal/files` | GET /api/terminal/files |
| `GET` | `/api/terminal/since` | GET /api/terminal/since |
| `GET` | `/api/terminal/tail` | GET /api/terminal/tail |

## 6. Примечания по валидации и упаковке

- Запустите `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` из корня репозитория `modules`.
- Архивы релизов требуют наличия `.tar.gz`, `.sha256` и подписи RSA-SHA256 `.sig.json` с идентификатором ключа `sgc-novus-modules` перед запуском строгой проверки подписей (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Известные оговорки для этого модуля:

- WebSocket-эндпоинт `GET /ws/instances/{nid}/pty` документируется в `panel-core/docs/api/asyncapi.ws.yaml`, а не в REST `openapi_3.1.yaml`.
