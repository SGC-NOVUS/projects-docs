---
id: module-terminal-index
cluster: novus-os
category: modules-modules-terminal
order: 10
status: active
version: 1.0.0
title: Термінал PTY і перегляд журналів
description: 'Надає інтерактивні браузерні сесії PTY-термінала з авторизацією за тікетом (`xterm` + розширення WebGL поверх WebSocket `GET /ws/instances/{nid}/pty`), що ретранслюються через `novus-panel` до `novus-age...'
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/terminal/docs/index.md
managed_by: sync_private_docs
---
# Термінал PTY і перегляд журналів

> **Статус:** Активний (Go Control-Plane) · **ID модуля:** `terminal` · **Версія на диску:** `1.0.0` · **Версія в реєстрі:** `1.0.0`

Надає інтерактивні браузерні сесії PTY-термінала з авторизацією за тікетом (`xterm` + розширення WebGL поверх WebSocket `GET /ws/instances/{nid}/pty`), що ретранслюються через `novus-panel` до `novus-agent` (`NovusAgent.PtyStream`), а також структурований перегляд і відстеження файлів журналів (`/api/terminal/{files,tail,since}`).

## Ключові можливості

- Випуск одноразових WebSocket-тікетів PTY (`POST /api/instances/{nid}/pty-ticket`).
- Потокова передача інтерактивного введення/виведення термінала через `GET /ws/instances/{nid}/pty?ticket=...` (описано в `panel-core/docs/api/asyncapi.ws.yaml`).
- Отримання списку журналів, виведення останніх рядків (`tail`) і вибірка за часовою міткою (`/api/terminal/files`, `/api/terminal/tail`, `/api/terminal/since`).

## Розділи документації

| Документ | Аудиторія | Вміст |
| --- | --- | --- |
| [Публічний огляд](public.en.md) | Усі користувачі | Стислий публічний огляд, що синхронізується з порталом документації |
| [Архітектура](architecture.md) | Інженери / SRE | Належність Go Control-Plane, транспорт агента, сховище БД та експлуатаційні межі |
| [Посібник користувача та оператора](manual.md) | Користувачі / оператори / адміністратори | Дозволи, покроковий робочий процес, змінні середовища й усунення несправностей |
| [Технічна специфікація](technical-spec.md) | Розробники / інтегратори | Перевірені метадані маніфесту, перелік вихідних файлів, усі 4 активні маршрути та статус пакування |
| [Зріз OpenAPI 3.1](openapi.yaml) | Інтегратори | Машиночитний контракт (4 шляхи, 4 операції, витягнуті з `panel-core`) |

## Пов'язана документація платформи

- `panel-core/docs/user/administration.md`
- `panel-core/docs/api/asyncapi.ws.yaml`
- `panel-core/docs/api-reference/grpc_agent_contract.md`
