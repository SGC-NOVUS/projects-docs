---
id: module-scheduler-manual
cluster: novus-os
category: modules-modules-scheduler
order: 40
status: active
version: 1.0.0
title: Планувальник завдань і Cron — Посібник користувача та оператора
description: Дозволи, покрокові робочі процеси, змінні конфігурації та усунення
  несправностей для модуля scheduler.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/scheduler/docs/manual.md
managed_by: sync_private_docs
---
# Планувальник завдань і Cron — Посібник користувача та оператора

> **Статус:** Активний (Go control-plane) · **ID модуля:** `scheduler` · **Версія:** `1.0.0`

## 1. Огляд

Керує повторюваними завданнями cron і багаторазовими скриптами Script Hub на сполучених вузлах `novus-agent`, забезпечуючи перевірку та попередній перегляд cron-виразів, ручні запуски, тригери виконання завдань за розкладом і журнали історії виконання.

## 2. Необхідні дозволи та відповідність ролей

### Активні дозволи середовища виконання Go (міграції `panel-core` `0014`, `0029`, `0042`)

- `platform.settings.manage` (спільний із `settings` у `allowedPanelModules`)

> **Примітка щодо початкового заповнення ролей:** у `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` успадковує `viewer` і **не отримує прямих додаткових прав**, доки адміністратор явно не призначить дозволи `platform.database.*`.

### Застарілі рядки, оголошені в `module.json`

- `platform.scheduler.read`
- `platform.scheduler.manage`

Чутливі операції зміни можуть повертати HTTP **`423 step_up_required`**, вимагаючи повторної перевірки TOTP MFA перед повторним надсиланням запиту.

## 3. Покроковий робочий процес

1. **Створіть скрипт (необов'язково):** відкрийте **Система -> Планувальник -> Script Hub** для зберігання багаторазових скриптів обслуговування.
2. **Визначте розклад:** натисніть **Додати завдання**, виберіть цільовий вузол, тип завдання, cron-вираз (перевірте найближчі часи запуску через **Попередній перегляд**) і параметри.
3. **Пробний запуск:** натисніть **Запустити зараз** (`/api/scheduler/run`) і переконайтеся, що виконання завершується з кодом виходу `0` у розділі **Історія**.

## 4. Змінні середовища та керування середовищем виконання

- `NOVUS_LICENSE_ENFORCEMENT`
- `NOVUS_AGENT_PANEL_URL` *(на `novus-agent`)*

## 5. Активні кінцеві точки Control-Plane (14 шляхів)

Повні схеми запитів/відповідей і визначення компонентів див. у [openapi.yaml](openapi.yaml).

| Метод(и) | Шлях | Опис |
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

## 6. Усунення несправностей

| Симптом / Помилка | Рішення |
| --- | --- |
| `scheduler_agent_contract_missing` | Переконайтеся, що `NOVUS_AGENT_PANEL_URL` і спільний секрет/токен налаштовані на цільовому `novus-agent`, щоб `panel_command_worker` підключався та оголошував `scheduler.task.execute`. |
| Завдання пропущено при увімкненій перевірці ліцензії (`on`) | Переконайтеся, що встановлено чинний ліцензійний токен Ed25519 (`NOVUS_PANEL_LICENSE_TOKEN_FILE`). Типове значення `NOVUS_LICENSE_ENFORCEMENT` — `off`. |

## 7. Відомі обмеження

- Застарілі PHP-файли в `src/Backend/` замінено на `core-go/internal/domains/scheduler`.

## 8. Пов'язані посібники

- `panel-core/docs/user/administration.md`
- `panel-core/docs/reference/background-workers.md`
