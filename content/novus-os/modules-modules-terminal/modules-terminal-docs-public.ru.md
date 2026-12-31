---
id: module-terminal-public
cluster: novus-os
category: modules-modules-terminal
order: 20
status: active
version: 1.0.0
title: "Терминал PTY и просмотр логов — публичное резюме"
description: "Предоставляет интерактивные браузерные сессии терминала PTY с доступом по тикету (xterm + дополнение WebGL поверх WebSocket GET /ws/instances/{nid}/pty), ретранслируемые через novus-panel на novus-agent..."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/terminal/docs/public.en.md
managed_by: sync_private_docs
---
# Терминал PTY и просмотр логов

- **ID модуля:** `terminal`
- **Статус:** Активен (Go Control-Plane)
- **Версия:** `1.0.0` (в реестре: `1.0.0`)
- **Режим выполнения:** `plugin`
- **Контракт платформы:** `panel-agent-api@1.0.0`
- **Активные пути OpenAPI 3.1:** 4 пути (4 операции)

## Резюме

Предоставляет интерактивные браузерные сессии терминала PTY с доступом по тикету (`xterm` + дополнение WebGL поверх WebSocket `GET /ws/instances/{nid}/pty`), ретранслируемые через `novus-panel` в `novus-agent` (`NovusAgent.PtyStream`), а также структурированный просмотр и отслеживание файлов логов (`/api/terminal/{files,tail,since}`).

## Возможности

- Выпуск одноразовых тикетов WebSocket для PTY (`POST /api/instances/{nid}/pty-ticket`).
- Потоковая передача интерактивного ввода-вывода терминала через `GET /ws/instances/{nid}/pty?ticket=...` (документировано в `panel-core/docs/api/asyncapi.ws.yaml`).
- Получение списка, просмотр последних строк (`tail`) и выборка логов по временной метке (`/api/terminal/files`, `/api/terminal/tail`, `/api/terminal/since`).

## Текущие ограничения и оговорки

- Конечная точка WebSocket `GET /ws/instances/{nid}/pty` документирована в `panel-core/docs/api/asyncapi.ws.yaml`, а не в REST `openapi_3.1.yaml`.

## Разрешения

- `platform.terminal.connect`
