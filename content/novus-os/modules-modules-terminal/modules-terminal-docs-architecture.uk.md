---
id: module-terminal-architecture
cluster: novus-os
category: modules-modules-terminal
order: 30
status: active
version: 1.0.0
title: Термінал PTY і перегляд журналів — архітектура
description: Належність Go Control-Plane, шлях виконання агента, межі даних та
  примітки щодо середовища виконання для модуля terminal.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/terminal/docs/architecture.md
managed_by: sync_private_docs
---
# Термінал PTY і перегляд журналів — архітектура

> **Статус:** Активний (Go Control-Plane) · **Режим виконання:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Межа володіння

- **Control-Plane (`panel-core`):** `internal/domains/terminal` (8 файлів Go, 2 маршрути mux, включно з WS) + `internal/domains/runtime` (3 маршрути `/api/terminal/*`)
- **Застарілий маніфест PHP-плагіна (`modules/terminal/module.json`):** оголошує провайдер `Novus\Modules\Terminal\ServiceProvider` і `compatibility.php: >=8.5` як історичні метадані плагіна; актуальне середовище виконання працює суворо на Go (`novus-panel` / `novus-id`).
- **Слот інтерфейсу:** Бічна панель (`route: /terminal`, `icon: terminal`, `order: 15`, `label: sidebar.terminal`)
- **Залежності:** Немає

## Архітектурні примітки часу виконання

- **Застарілий шлях `/ws/console` виведено з експлуатації.** Актуальний потік: `POST /api/instances/{nid}/pty-ticket` (підписується за допомогою `NOVUS_PTY_TICKET_SECRET`) -> `GET /ws/instances/{nid}/pty?ticket=...` (`coder/websocket`).
- На `novus-agent` PTY запускає лише виконувані файли з `NOVUS_AGENT_PTY_ALLOWED_SHELLS` (за замовчуванням 10 стандартних оболонок) із мінімальним очищеним середовищем (`PATH`, `HOME`, `TERM`, `LANG`, `USER`, `LOGNAME`).
- Шаблон Nginx за замовчуванням вимикає журнали доступу та помилок для `/ws/instances/` і задає `proxy_read_timeout 3600s`.
- Пам'ятайте: SSH-порт `:2022` у `novus-agent` працює **лише для SFTP** — інтерактивні оболонки завжди проходять через цей потік WebSocket PTY.

## Змінні середовища, що впливають на цей модуль

- `NOVUS_PTY_TICKET_SECRET`
- `NOVUS_PTY_ALLOWED_ORIGINS`
- `NOVUS_AGENT_PTY_ALLOWED_SHELLS` *(на агенті)*

## Структура вихідних файлів (`modules/terminal/`)

| Шар | Кількість файлів | Статус |
| --- | ---: | --- |
| `src/Backend/` | 3 | Застаріла еталонна реалізація на PHP |
| `src/Frontend/` | 3 | Вихідні файли Vue / JS / CSS |
| `src/Agent/` | 0 | Логіка хост-агента міститься в `SGC-NOVUS/agent-core` |
| `database/` | 0 | Міграції PostgreSQL 18 (авторитетний набір у `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Автоматизовані тести в цьому репозиторії модулів |

## Відомі обмеження

- Кінцева точка WebSocket `GET /ws/instances/{nid}/pty` документована в `panel-core/docs/api/asyncapi.ws.yaml`, а не в REST-специфікації `openapi_3.1.yaml`.
