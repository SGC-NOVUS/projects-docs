---
id: module-terminal-architecture
cluster: novus-os
category: modules-modules-terminal
order: 30
status: active
version: 1.0.0
title: Терминал PTY и просмотр журналов — архитектура
description: Принадлежность Go Control-Plane, путь выполнения агента, границы данных
  и примечания по среде выполнения для модуля terminal.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/terminal/docs/architecture.md
managed_by: sync_private_docs
---
# Терминал PTY и просмотр журналов — архитектура

> **Статус:** Активен (Go Control-Plane) · **Режим выполнения:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Граница владения

- **Control-Plane (`panel-core`):** `internal/domains/terminal` (8 файлов Go, 2 маршрута mux, включая WS) + `internal/domains/runtime` (3 маршрута `/api/terminal/*`)
- **Устаревший манифест PHP-плагина (`modules/terminal/module.json`):** объявляет провайдер `Novus\Modules\Terminal\ServiceProvider` и `compatibility.php: >=8.5` как исторические метаданные плагина; актуальная среда выполнения работает строго на Go (`novus-panel` / `novus-id`).
- **Слот интерфейса:** Боковая панель (`route: /terminal`, `icon: terminal`, `order: 15`, `label: sidebar.terminal`)
- **Зависимости:** Нет

## Архитектурные примечания времени выполнения

- **Устаревший путь `/ws/console` выведен из эксплуатации.** Актуальный поток: `POST /api/instances/{nid}/pty-ticket` (подписывается с помощью `NOVUS_PTY_TICKET_SECRET`) -> `GET /ws/instances/{nid}/pty?ticket=...` (`coder/websocket`).
- На `novus-agent` PTY запускает только исполняемые файлы из `NOVUS_AGENT_PTY_ALLOWED_SHELLS` (по умолчанию 10 стандартных оболочек) с минимальным очищенным окружением (`PATH`, `HOME`, `TERM`, `LANG`, `USER`, `LOGNAME`).
- Шаблон Nginx по умолчанию отключает журналы доступа и ошибок для `/ws/instances/` и задаёт `proxy_read_timeout 3600s`.
- Помните: SSH-порт `:2022` у `novus-agent` работает **только для SFTP** — интерактивные оболочки всегда проходят через этот поток WebSocket PTY.

## Переменные окружения, влияющие на этот модуль

- `NOVUS_PTY_TICKET_SECRET`
- `NOVUS_PTY_ALLOWED_ORIGINS`
- `NOVUS_AGENT_PTY_ALLOWED_SHELLS` *(на агенте)*

## Структура исходных файлов (`modules/terminal/`)

| Слой | Количество файлов | Статус |
| --- | ---: | --- |
| `src/Backend/` | 3 | Устаревшая эталонная реализация на PHP |
| `src/Frontend/` | 3 | Исходники Vue / JS / CSS |
| `src/Agent/` | 0 | Логика хост-агента находится в `SGC-NOVUS/agent-core` |
| `database/` | 0 | Миграции PostgreSQL 18 (авторитетный набор в `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Автоматизированные тесты в этом репозитории модулей |

## Известные ограничения

- Конечная точка WebSocket `GET /ws/instances/{nid}/pty` документирована в `panel-core/docs/api/asyncapi.ws.yaml`, а не в REST-спецификации `openapi_3.1.yaml`.
