---
id: module-terminal-index
cluster: novus-os
category: modules-modules-terminal
order: 10
status: active
version: 1.0.0
title: Терминал PTY и просмотр журналов
description: 'Предоставляет интерактивные браузерные сессии PTY-терминала с авторизацией по тикету (`xterm` + дополнение WebGL поверх WebSocket `GET /ws/instances/{nid}/pty`), ретранслируемые через `novus-panel` в `novus-age...'
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/terminal/docs/index.md
managed_by: sync_private_docs
---
# Терминал PTY и просмотр журналов

> **Статус:** Активен (Go Control-Plane) · **ID модуля:** `terminal` · **Версия на диске:** `1.0.0` · **Версия в реестре:** `1.0.0`

Предоставляет интерактивные браузерные сессии PTY-терминала с авторизацией по тикету (`xterm` + дополнение WebGL поверх WebSocket `GET /ws/instances/{nid}/pty`), ретранслируемые через `novus-panel` в `novus-agent` (`NovusAgent.PtyStream`), а также структурированный просмотр и отслеживание файлов журналов (`/api/terminal/{files,tail,since}`).

## Ключевые возможности

- Выпуск одноразовых WebSocket-тикетов PTY (`POST /api/instances/{nid}/pty-ticket`).
- Потоковая передача интерактивного ввода/вывода терминала через `GET /ws/instances/{nid}/pty?ticket=...` (описано в `panel-core/docs/api/asyncapi.ws.yaml`).
- Получение списка журналов, вывод последних строк (`tail`) и выборка по временной метке (`/api/terminal/files`, `/api/terminal/tail`, `/api/terminal/since`).

## Разделы документации

| Документ | Аудитория | Содержание |
| --- | --- | --- |
| [Публичная сводка](public.en.md) | Все пользователи | Краткий публичный обзор, синхронизируемый с порталом документации |
| [Архитектура](architecture.md) | Инженеры / SRE | Принадлежность Go Control-Plane, транспорт агента, хранилище БД и эксплуатационные границы |
| [Руководство пользователя и оператора](manual.md) | Пользователи / операторы / администраторы | Разрешения, пошаговый рабочий процесс, переменные окружения и устранение неполадок |
| [Техническая спецификация](technical-spec.md) | Разработчики / интеграторы | Проверенные метаданные манифеста, перечень исходных файлов, все 4 активных маршрута и статус упаковки |
| [Срез OpenAPI 3.1](openapi.yaml) | Интеграторы | Машиночитаемый контракт (4 пути, 4 операции, извлечённые из `panel-core`) |

## Связанная документация платформы

- `panel-core/docs/user/administration.md`
- `panel-core/docs/api/asyncapi.ws.yaml`
- `panel-core/docs/api-reference/grpc_agent_contract.md`
