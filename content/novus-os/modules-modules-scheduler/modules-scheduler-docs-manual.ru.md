---
id: module-scheduler-manual
cluster: novus-os
category: modules-modules-scheduler
order: 40
status: active
version: 1.0.0
title: Планировщик задач и Cron — Руководство пользователя и оператора
description: Разрешения, пошаговые рабочие процессы, переменные конфигурации и устранение
  неполадок для модуля scheduler.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/scheduler/docs/manual.md
managed_by: sync_private_docs
---
# Планировщик задач и Cron — Руководство пользователя и оператора

> **Статус:** Активен (Go control-plane) · **ID модуля:** `scheduler` · **Версия:** `1.0.0`

## 1. Обзор

Управляет повторяющимися задачами cron и повторно используемыми скриптами Script Hub на сопряжённых узлах `novus-agent`, предоставляя проверку и предпросмотр cron-выражений, ручные запуски, триггеры выполнения задач по расписанию и журналы истории выполнения.

## 2. Требуемые разрешения и соответствие ролей

### Активные разрешения среды выполнения Go (миграции `panel-core` `0014`, `0029`, `0042`)

- `platform.settings.manage` (разделяется с `settings` в `allowedPanelModules`)

> **Примечание о начальном заполнении ролей:** в `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` наследует `viewer` и **не получает прямых дополнительных прав**, пока администратор явно не назначит разрешения `platform.database.*`.

### Устаревшие строки, объявленные в `module.json`

- `platform.scheduler.read`
- `platform.scheduler.manage`

Критические операции изменения могут возвращать HTTP **`423 step_up_required`**, запрашивая повторную проверку TOTP MFA перед повтором запроса.

## 3. Пошаговый рабочий процесс

1. **Создайте скрипт (необязательно):** откройте **Система -> Планировщик -> Script Hub** для хранения повторно используемых скриптов обслуживания.
2. **Создайте расписание:** нажмите **Добавить задачу**, выберите целевой узел, тип задачи, cron-выражение (проверьте ближайшие времена запуска через **Предпросмотр**) и параметры.
3. **Пробный запуск:** нажмите **Запустить сейчас** (`/api/scheduler/run`) и убедитесь, что выполнение завершается с кодом выхода `0` в разделе **История**.

## 4. Переменные окружения и управление средой выполнения

- `NOVUS_LICENSE_ENFORCEMENT`
- `NOVUS_AGENT_PANEL_URL` *(на `novus-agent`)*

## 5. Активные конечные точки Control-Plane (14 путей)

Полные схемы запросов/ответов и определения компонентов см. в [openapi.yaml](openapi.yaml).

| Метод(ы) | Путь | Описание |
| --- | --- | --- |
| `POST` | `/api/scheduler/add` | POST /api/scheduler/add |
| `GET` | `/api/scheduler/history` | GET /api/scheduler/history |
| `GET` | `/api/scheduler/list` | GET /api/scheduler/list |
| `POST` | `/api/scheduler/preview` | POST /api/scheduler/preview |
| `POST` | `/api/scheduler/remove` | POST /api/scheduler/remove |
| `POST` | `/api/scheduler/run` | POST /api/scheduler/run |
| `POST` | `/api/scheduler/run-due` | POST /api/scheduler/run-due |
| `GET` | `/api/scheduler/script-hub` | GET /api/scheduler/script-hub |
| `POST` | `/api/scheduler/script/delete` | POST /api/scheduler/script/delete |
| `GET` | `/api/scheduler/script/read` | GET /api/scheduler/script/read |
| `POST` | `/api/scheduler/script/save` | POST /api/scheduler/script/save |
| `GET` | `/api/scheduler/types` | GET /api/scheduler/types |
| `POST` | `/api/scheduler/update` | POST /api/scheduler/update |
| `POST` | `/api/scheduler/validate` | POST /api/scheduler/validate |

## 6. Устранение неполадок

| Симптом / Ошибка | Решение |
| --- | --- |
| `scheduler_agent_contract_missing` | Убедитесь, что `NOVUS_AGENT_PANEL_URL` и общий секрет/токен настроены на целевом `novus-agent`, чтобы `panel_command_worker` подключался и объявлял `scheduler.task.execute`. |
| Задача пропущена при включённой проверке лицензии (`on`) | Убедитесь, что установлен действующий лицензионный токен Ed25519 (`NOVUS_PANEL_LICENSE_TOKEN_FILE`). Значение `NOVUS_LICENSE_ENFORCEMENT` по умолчанию — `off`. |

## 7. Известные ограничения

- Устаревшие PHP-файлы в `src/Backend/` заменены на `core-go/internal/domains/scheduler`.

## 8. Связанные руководства

- `panel-core/docs/user/administration.md`
- `panel-core/docs/reference/background-workers.md`
