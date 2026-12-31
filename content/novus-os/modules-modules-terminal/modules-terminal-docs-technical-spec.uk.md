---
id: module-terminal-technical-spec
cluster: novus-os
category: modules-modules-terminal
order: 50
status: active
version: 1.0.0
title: Термінал PTY і переглядач логів — технічна специфікація
description: Підтверджений контракт маніфесту, володіння Go-доменами, повний реєстр файлів, карта ендпоінтів OpenAPI 3.1 і статус підпису релізів для модуля terminal.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/terminal/docs/technical-spec.md
managed_by: sync_private_docs
---
# Термінал PTY і переглядач логів — технічна специфікація

## 1. Паритет маніфесту та реєстру

| Поле | Значення |
| --- | --- |
| **ID / Slug** | `terminal` |
| **Версія (`module.json` на диску)** | `1.0.0` |
| **Версія (`registry/index.json`)** | `1.0.0` |
| **Категорія / ядро** | `core` / `is_core=true` |
| **Режим рантайму** | `plugin` |
| **Контракт платформи** | `panel-agent-api@1.0.0` |
| **Клас провайдера (застарілий маніфест)** | `Novus\Modules\Terminal\ServiceProvider` |
| **Сумісність (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(застаріле PHP-поле — робочий рантайм використовує Go `1.27`)* |
| **Доступність установлення під час налаштування** | `false`  |
| **Слот UI** | Бічна панель (`route: /terminal`, `icon: terminal`, `order: 15`, `label: sidebar.terminal`) |
| **Залежності** | Немає |
| **Артефакти релізу (`releases/terminal/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Володіння Go Control-Plane (`panel-core`)

- **Статус:** Активний (Go Control-Plane)
- **Go-домен(и):** `internal/domains/terminal` (8 Go-файлів, 2 маршрути mux, включно з WS) + `internal/domains/runtime` (3 маршрути `/api/terminal/*`)
- **Зріз OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **4 шляхи**, **4 операції**

## 3. Оголошені дозволи

- `platform.terminal.connect`

## 4. Підтверджений реєстр вихідних файлів

### `src/Backend/` (3 файли)

- `Controllers/TerminalController.php`
- `Routes/api_terminal.php`
- `Services/Terminal/LogViewerService.php`

### `src/Frontend/` (3 файли)

- `Terminal/routes.ts`
- `Terminal/style.css`
- `Terminal/views/TerminalIndex.vue`

### `database/` (0 файлів)

*(немає)*

### `tests/` (0 файлів)

*(немає)*

### `src/Agent/` (0 файлів)

*(немає)*

## 5. Матриця активних ендпоінтів OpenAPI 3.1

| Метод(и) | Шлях | Опис |
| --- | --- | --- |
| `POST` | `/api/instances/{nid}/pty-ticket` | Випустити одноразовий тікет консолі контейнера |
| `GET` | `/api/terminal/files` | GET /api/terminal/files |
| `GET` | `/api/terminal/since` | GET /api/terminal/since |
| `GET` | `/api/terminal/tail` | GET /api/terminal/tail |

## 6. Примітки щодо валідації та пакування

- Запустіть `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` із кореня репозиторію `modules`.
- Архіви релізів потребують наявності `.tar.gz`, `.sha256` і підпису RSA-SHA256 `.sig.json` з ідентифікатором ключа `sgc-novus-modules` перед запуском суворої перевірки підписів (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Відомі застереження для цього модуля:

- WebSocket-ендпоінт `GET /ws/instances/{nid}/pty` документується в `panel-core/docs/api/asyncapi.ws.yaml`, а не в REST `openapi_3.1.yaml`.
