---
id: module-overview-manual
cluster: novus-os
category: modules-modules-overview
order: 40
status: active
version: 1.0.0
title: "Огляд і системна панель керування — посібник користувача та оператора"
description: "Дозволи, покрокові робочі процеси експлуатації, змінні конфігурації та усунення несправностей для модуля overview."
last_updated: '2026-12-31'
source_locale: en
locale: uk
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/overview/docs/manual.md
managed_by: sync_private_docs
translation_status: translated
---
# Огляд і системна панель керування — посібник користувача та оператора

> **Статус:** Активний (Control-Plane Go) · **ID модуля:** `overview` · **Версія:** `1.0.0`

## 1. Огляд

Основна стартова панель керування, яка відображає стан вибраного вузла, телеметрію CPU/RAM/диска, кількість запущених контейнерів і вебсайтів, сповіщення, стрічку завдань, перевірки оновлень ОС, помічники встановлення Docker і захищені дії обслуговування хоста.

## 2. Необхідні дозволи та зіставлення ролей

### Активні дозволи середовища виконання Go (міграції `panel-core` `0014`, `0029`, `0042`)

- `access.dashboard.view`
- `platform.dashboard.view`

> **Примітка щодо заповнення ролей:** У `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` успадковує `viewer` і **не отримує прямих додаткових прав**, доки адміністратор явно не призначить дозволи `platform.database.*`.

### Рядки, оголошені в застарілому `module.json`

- `platform.dashboard.read`

Критичні операції зміни можуть повертати HTTP **`423 step_up_required`**, запитуючи повторне підтвердження TOTP MFA перед повторною спробою.

## 3. Покроковий робочий процес експлуатації

1. **Виберіть контекст вузла:** Використовуйте селектор вузлів на верхній панелі інструментів для перемикання між локальними та спареними віддаленими вузлами.
2. **Перегляньте ключові показники та сповіщення:** Перевірте використання CPU, RAM і диска (точка монтування за замовчуванням `/`), співвідношення запущених і зупинених екземплярів, а також непрочитані сповіщення.
3. **Розберіть оновлення та проблеми:** Переходьте за швидкими посиланнями до розділів **Вузли**, **Моніторинг** або **Резервні копії**, якщо на будь-якій картці відображаються попередження або стан `offline`.

## 4. Змінні середовища та керування середовищем виконання

- `NOVUS_AGENT_TELEMETRY_DISK_MOUNT` *(на `novus-agent`, за замовчуванням `/`)*

## 5. Активні ендпоінти Control-Plane (22 шляхи)

Повні схеми запитів і відповідей, а також визначення компонентів див. у [openapi.yaml](openapi.yaml).

| Метод(и) | Шлях | Опис |
| --- | --- | --- |
| `POST` | `/api/dashboard/agent/clear-cache` | POST /api/dashboard/agent/clear-cache |
| `POST` | `/api/dashboard/agent/process-kill` | POST /api/dashboard/agent/process-kill |
| `POST` | `/api/dashboard/agent/system-reboot` | POST /api/dashboard/agent/system-reboot |
| `POST` | `/api/dashboard/agent/system-repair` | POST /api/dashboard/agent/system-repair |
| `GET` | `/api/dashboard/docker` | GET /api/dashboard/docker |
| `GET` | `/api/dashboard/docker-containers` | GET /api/dashboard/docker-containers |
| `POST` | `/api/dashboard/docker-containers/delete` | POST /api/dashboard/docker-containers/delete |
| `GET` | `/api/dashboard/docker-images` | GET /api/dashboard/docker-images |
| `POST` | `/api/dashboard/docker-images/delete` | POST /api/dashboard/docker-images/delete |
| `GET` | `/api/dashboard/docker-info` | GET /api/dashboard/docker-info |
| `POST` | `/api/dashboard/docker-prune` | POST /api/dashboard/docker-prune |
| `POST` | `/api/dashboard/drop-caches` | POST /api/dashboard/drop-caches |
| `GET` | `/api/dashboard/host` | GET /api/dashboard/host |
| `POST` | `/api/dashboard/install-docker` | POST /api/dashboard/install-docker |
| `GET` | `/api/dashboard/install-docker-status` | GET /api/dashboard/install-docker-status |
| `GET` | `/api/dashboard/node-context` | GET /api/dashboard/node-context |
| `GET` | `/api/dashboard/nodes` | GET /api/dashboard/nodes |
| `GET` | `/api/dashboard/notifications` | Читання завершених подій планувальника та резервного копіювання |
| `GET` | `/api/dashboard/snapshot` | GET /api/dashboard/snapshot |
| `GET` | `/api/dashboard/summary` | GET /api/dashboard/summary |
| `GET` | `/api/dashboard/system/updates` | Перевірка останнього опублікованого релізу Go-панелі |
| `GET` | `/api/dashboard/tasks` | Список активних завдань планувальника та планів резервного копіювання |

## 6. Усунення несправностей

| Симптом / Помилка | Рішення |
| --- | --- |
| Панель керування показує вузол у стані offline | Переконайтеся, що служба `novus-agent.service` запущена на вузлі, перевірте TCP `9443`, розсинхронізацію NTP (`±15s`) і відкрийте розділ **Інфраструктура -> Вузли**. |
| Розбіжність версій у репозиторії `modules` | У `modules/CHANGELOG.md` вказано `1.1.0`, у `CHANGELOG.md` модуля — `1.1.1`, тоді як у `module.json` і `registry/index.json` вказано `1.0.0`. |

## 7. Відомі обмеження

- Розбіжність версій між `module.json` (`1.0.0`), `registry/index.json` (`1.0.0`), `modules/CHANGELOG.md` (`1.1.0`) і `CHANGELOG.md` модуля (`1.1.1`).
- Застарілий файл маршрутів PHP `src/Backend/Routes/api_system_core.php` містить неробоче посилання на видалений шлях `$projectRoot/app/Modules/SystemCore/Routes/...`.

## 8. Повʼязані посібники

- `panel-core/docs/user/overview-monitoring-ims.md`
