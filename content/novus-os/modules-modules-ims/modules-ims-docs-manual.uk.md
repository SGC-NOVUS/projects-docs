---
id: module-ims-manual
cluster: novus-os
category: modules-modules-ims
order: 40
status: active
version: 1.0.0
title: "IMS (система керування інцидентами) — посібник користувача та оператора"
description: "Дозволи, покрокові робочі процеси, змінні конфігурації та усунення несправностей для модуля ims."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/ims/docs/manual.md
managed_by: sync_private_docs
---
# IMS (система керування інцидентами) — посібник користувача та оператора

> **Статус:** Активний (Go Control-Plane) · **ID модуля:** `ims` · **Версія:** `1.0.0`

## 1. Огляд

Відстежує інфраструктурні інциденти, збої, вікна обслуговування, попередню оцінку критичності та SLA, переходи життєвого циклу інцидентів, тестові сповіщення в Telegram і архівацію закритих записів `sd_tickets` в ізольованій базі даних `novus_sd` PostgreSQL 18.

## 2. Необхідні дозволи та зіставлення ролей

### Активні дозволи Go Runtime (міграції `panel-core` `0014`, `0029`, `0042`)

- `platform.incident.manage` (`admin`, `operator` напряму; успадковується вгору за ієрархією)

> **Примітка щодо початкового заповнення ролей:** У `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` успадковує `viewer` і **не отримує прямих додаткових привілеїв**, доки адміністратор явно не призначить дозволи `platform.database.*`.

### Застарілі рядки, оголошені в `module.json`

- `platform.ims.read`
- `platform.ims.manage`

Конфіденційні операції зміни стану можуть повертати HTTP **`423 step_up_required`**, вимагаючи свіжої перевірки TOTP MFA перед повторною спробою.

## 3. Покроковий робочий процес

1. **Перегляньте активні інциденти:** Відкрийте **Огляд -> IMS / Service Desk** (`/service-desk`), щоб перевірити активні сповіщення, рівні критичності та зачеплені вузли або сервіси.
2. **Створіть інцидент:** Вкажіть заголовок, рівень критичності, зачеплений сервіс або вузол, час початку та первинну діагностику; перевірте попередній розрахунок SLA перед публікацією.
3. **Координуйте оновлення та закрийте інцидент:** Додавайте оновлення статусу під час усунення та закрийте інцидент із описом першопричини після підтвердження стабільності сервісу.
4. **Перевірте архівацію:** Переконайтеся, що `sd_archiver` завершує запуски без помилок, і налаштуйте `NOVUS_SD_ARCHIVE_MONTHS` відповідно до політики зберігання.

## 4. Змінні середовища та параметри середовища виконання

- `NOVUS_SD_ARCHIVE_MONTHS`
- `NOVUS_SD_POSTGRES_DSN`
- `TELEGRAM_BOT_TOKEN`
- `TELEGRAM_CHAT_ID`

## 5. Активні ендпоінти Control-Plane (11 шляхів)

Повні схеми запитів/відповідей та визначення компонентів дивіться в [openapi.yaml](openapi.yaml).

| Метод(и) | Шлях | Опис |
| --- | --- | --- |
| `GET` | `/api/ims/incidents` | GET /api/ims/incidents |
| `POST` | `/api/ims/incidents/close` | POST /api/ims/incidents/close |
| `POST` | `/api/ims/incidents/create` | POST /api/ims/incidents/create |
| `POST` | `/api/ims/incidents/delete` | POST /api/ims/incidents/delete |
| `GET` | `/api/ims/incidents/get` | GET /api/ims/incidents/get |
| `POST` | `/api/ims/incidents/update` | POST /api/ims/incidents/update |
| `POST` | `/api/ims/incidents/validate` | POST /api/ims/incidents/validate |
| `POST` | `/api/ims/service-desk/archive` | POST /api/ims/service-desk/archive |
| `GET` | `/api/ims/sla/preview` | GET /api/ims/sla/preview |
| `GET` | `/api/ims/stats` | GET /api/ims/stats |
| `POST` | `/api/ims/telegram/test` | POST /api/ims/telegram/test |

## 6. Усунення несправностей

| Симптом / Помилка | Рішення |
| --- | --- |
| Не вдається завантажити список інцидентів | Переконайтеся, що база даних `novus_sd` існує, застосовано міграції включно з `0013`, а `NOVUS_SD_POSTGRES_DSN` та права ролі налаштовано коректно. |
| Збій тестового сповіщення в Telegram | Перевірте `TELEGRAM_BOT_TOKEN` і `TELEGRAM_CHAT_ID` у розділі **Налаштування -> Інтеграції** (**Settings -> Integrations**) та підтвердьте вихідний доступ по HTTPS. |
| Застаріла колізія `slots.sidebar.order` | У `registry/index.json` досі вказано `order: 2` (конфлікт із `monitoring`), тоді як у `module.json` на диску значення вже виправлено на `order: 1`. |

## 7. Відомі застереження

- Дані в `registry/index.json` застарілі для `slots.sidebar.order` (`2` у реєстрі проти `1` на диску).
- Застарілі PHP-файли в `src/Backend/` замінено реалізацією `core-go/internal/domains/ims`.

## 8. Пов'язані посібники

- `panel-core/docs/user/overview-monitoring-ims.md`
- `panel-core/docs/reference/background-workers.md`
- `panel-core/docs/reference/database-migrations.md`
