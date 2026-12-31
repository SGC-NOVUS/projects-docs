---
id: module-terminal-public
cluster: novus-os
category: modules-modules-terminal
order: 20
status: active
version: 1.0.0
title: "Термінал PTY і перегляд логів — публічне резюме"
description: "Надає інтерактивні браузерні сесії терміналу PTY з доступом за тикетом (xterm + доповнення WebGL поверх WebSocket GET /ws/instances/{nid}/pty), що ретранслюються через novus-panel до novus-agent..."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/terminal/docs/public.en.md
managed_by: sync_private_docs
---
# Термінал PTY і перегляд логів

- **ID модуля:** `terminal`
- **Статус:** Активний (Go Control-Plane)
- **Версія:** `1.0.0` (у реєстрі: `1.0.0`)
- **Режим виконання:** `plugin`
- **Контракт платформи:** `panel-agent-api@1.0.0`
- **Активні шляхи OpenAPI 3.1:** 4 шляхи (4 операції)

## Резюме

Надає інтерактивні браузерні сесії терміналу PTY з доступом за тикетом (`xterm` + доповнення WebGL поверх WebSocket `GET /ws/instances/{nid}/pty`), що ретранслюються через `novus-panel` до `novus-agent` (`NovusAgent.PtyStream`), а також структурований перегляд і відстеження файлів логів (`/api/terminal/{files,tail,since}`).

## Можливості

- Випуск одноразових тикетів WebSocket для PTY (`POST /api/instances/{nid}/pty-ticket`).
- Потокове передавання інтерактивного введення-виведення терміналу через `GET /ws/instances/{nid}/pty?ticket=...` (документовано в `panel-core/docs/api/asyncapi.ws.yaml`).
- Отримання списку, перегляд останніх рядків (`tail`) і вибірка логів за часовою міткою (`/api/terminal/files`, `/api/terminal/tail`, `/api/terminal/since`).

## Поточні обмеження та застереження

- Кінцева точка WebSocket `GET /ws/instances/{nid}/pty` документована в `panel-core/docs/api/asyncapi.ws.yaml`, а не в REST `openapi_3.1.yaml`.

## Дозволи

- `platform.terminal.connect`
