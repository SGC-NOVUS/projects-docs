---
id: module-terminal-manual
cluster: novus-os
category: modules-modules-terminal
order: 40
status: active
version: 1.0.0
title: Терминал PTY и просмотрщик логов — руководство пользователя и оператора
description: Разрешения, пошаговые рабочие процессы, переменные конфигурации и устранение неполадок для модуля terminal.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/terminal/docs/manual.md
managed_by: sync_private_docs
---
# Терминал PTY и просмотрщик логов — руководство пользователя и оператора

> **Статус:** Активен (Go Control-Plane) · **ID модуля:** `terminal` · **Версия:** `1.0.0`

## 1. Обзор

Предоставляет интерактивные браузерные сеансы терминала PTY с доступом по тикетам (`xterm` + аддон WebGL поверх WebSocket `GET /ws/instances/{nid}/pty`), ретранслируемые через `novus-panel` в `novus-agent` (`NovusAgent.PtyStream`), а также структурированный просмотр/отслеживание файлов логов (`/api/terminal/{files,tail,since}`).

## 2. Необходимые разрешения и сопоставление ролей

### Активные разрешения Go-рантайма (миграции `panel-core` `0014`, `0029`, `0042`)

- `instance.console` (для PTY экземпляра на `/dockers/servers/:id`)
- `platform.terminal.access` (сопоставляется вместе с `instance.console` с `terminal` в `allowedPanelModules` и `allowedIdentityModules`)

> **Примечание о предзаполнении ролей:** в `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` наследует `viewer` и **не получает никаких дополнительных прямых выдач прав**, пока администратор явно не назначит разрешения `platform.database.*`.

### Устаревшие строки, объявленные в `module.json`

- `platform.terminal.connect`

Критические операции изменения могут возвращать HTTP **`423 step_up_required`**, запрашивая повторную MFA-проверку TOTP перед повторной попыткой.

## 3. Пошаговый рабочий процесс оператора

1. **Откройте терминал:** перейдите в **Администрирование -> Терминал** (`/terminal`) или нажмите **Консоль** внутри карточки любого запущенного экземпляра (требуется `platform.terminal.connect`).
2. **Проверьте сеанс и таймаут:** сеансы автоматически закрываются после простоя/разрыва соединения или истечения срока действия тикета; при переподключении запросите новый тикет.
3. **Изучите логи:** используйте браузер логов (`/api/terminal/files`, `/tail`, `/since`) для просмотра ограниченных по размеру логов хоста/экземпляра без запуска полноценной оболочки.

## 4. Переменные окружения и элементы управления рантаймом

- `NOVUS_PTY_TICKET_SECRET`
- `NOVUS_PTY_ALLOWED_ORIGINS`
- `NOVUS_AGENT_PTY_ALLOWED_SHELLS` *(на агенте)*

## 5. Активные эндпоинты Control-Plane (4 пути)

Полные схемы запросов/ответов и определения компонентов см. в [openapi.yaml](openapi.yaml).

| Метод(ы) | Путь | Описание |
| --- | --- | --- |
| `POST` | `/api/instances/{nid}/pty-ticket` | Выпустить одноразовый тикет консоли контейнера |
| `GET` | `/api/terminal/files` | GET /api/terminal/files |
| `GET` | `/api/terminal/since` | GET /api/terminal/since |
| `GET` | `/api/terminal/tail` | GET /api/terminal/tail |

## 6. Устранение неполадок

| Симптом / ошибка | Решение |
| --- | --- |
| WebSocket 403 / Origin отклонён | Убедитесь, что `NOVUS_PTY_ALLOWED_ORIGINS` соответствует источнику (origin) вашего браузера (`https://panel.domain.com`). |
| Тикет истёк / недействителен | Тикеты PTY одноразовые и короткоживущие; обновите представление терминала, чтобы выпустить новый тикет. |
| Исполняемый файл оболочки запрещён | Убедитесь, что запрашиваемая оболочка указана в `NOVUS_AGENT_PTY_ALLOWED_SHELLS` на узле агента. |

## 7. Известные оговорки

- WebSocket-эндпоинт `GET /ws/instances/{nid}/pty` документируется в `panel-core/docs/api/asyncapi.ws.yaml`, а не в REST `openapi_3.1.yaml`.

## 8. Связанные руководства

- `panel-core/docs/user/administration.md`
- `panel-core/docs/api/asyncapi.ws.yaml`
- `panel-core/docs/api-reference/grpc_agent_contract.md`
