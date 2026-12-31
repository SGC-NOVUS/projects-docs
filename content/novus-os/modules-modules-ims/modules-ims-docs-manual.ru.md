---
id: module-ims-manual
cluster: novus-os
category: modules-modules-ims
order: 40
status: active
version: 1.0.0
title: "IMS (система управления инцидентами) — руководство пользователя и оператора"
description: "Разрешения, пошаговые рабочие процессы, переменные конфигурации и устранение неполадок для модуля ims."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/ims/docs/manual.md
managed_by: sync_private_docs
---
# IMS (система управления инцидентами) — руководство пользователя и оператора

> **Статус:** Активен (Go Control-Plane) · **ID модуля:** `ims` · **Версия:** `1.0.0`

## 1. Обзор

Отслеживает инфраструктурные инциденты, сбои, окна обслуживания, предварительную оценку критичности и SLA, переходы жизненного цикла инцидентов, тестовые уведомления в Telegram и архивацию закрытых записей `sd_tickets` в изолированной базе данных `novus_sd` PostgreSQL 18.

## 2. Необходимые разрешения и сопоставление ролей

### Активные разрешения Go Runtime (миграции `panel-core` `0014`, `0029`, `0042`)

- `platform.incident.manage` (`admin`, `operator` напрямую; наследуется вверх по иерархии)

> **Примечание о начальном заполнении ролей:** В `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` наследует `viewer` и **не получает прямых дополнительных привилегий**, пока администратор явно не назначит разрешения `platform.database.*`.

### Устаревшие строки, объявленные в `module.json`

- `platform.ims.read`
- `platform.ims.manage`

Конфиденциальные изменяющие операции могут возвращать HTTP **`423 step_up_required`**, запрашивая повторную проверку TOTP MFA перед повторной попыткой.

## 3. Пошаговый рабочий процесс

1. **Просмотрите активные инциденты:** Откройте **Обзор -> IMS / Service Desk** (`/service-desk`), чтобы проверить активные оповещения, уровни критичности и затронутые узлы или сервисы.
2. **Создайте инцидент:** Укажите заголовок, уровень критичности, затронутый сервис или узел, время начала и первичную диагностику; проверьте предварительный расчёт SLA перед публикацией.
3. **Публикуйте обновления и закройте инцидент:** Добавляйте обновления статуса в ходе устранения и закройте инцидент с описанием первопричины после подтверждения стабильности сервиса.
4. **Проверьте архивацию:** Убедитесь, что `sd_archiver` завершает запуски без ошибок, и настройте `NOVUS_SD_ARCHIVE_MONTHS` в соответствии с политикой хранения.

## 4. Переменные окружения и параметры среды выполнения

- `NOVUS_SD_ARCHIVE_MONTHS`
- `NOVUS_SD_POSTGRES_DSN`
- `TELEGRAM_BOT_TOKEN`
- `TELEGRAM_CHAT_ID`

## 5. Активные эндпоинты Control-Plane (11 путей)

Полные схемы запросов/ответов и описания компонентов приведены в [openapi.yaml](openapi.yaml).

| Метод(ы) | Путь | Описание |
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

## 6. Устранение неполадок

| Симптом / Ошибка | Решение |
| --- | --- |
| Не удаётся загрузить список инцидентов | Убедитесь, что база данных `novus_sd` существует, применены миграции включая `0013`, а `NOVUS_SD_POSTGRES_DSN` и права роли настроены корректно. |
| Сбой тестового уведомления в Telegram | Проверьте `TELEGRAM_BOT_TOKEN` и `TELEGRAM_CHAT_ID` в разделе **Настройки -> Интеграции** (**Settings -> Integrations**) и подтвердите исходящий доступ по HTTPS. |
| Устаревшая коллизия `slots.sidebar.order` | В `registry/index.json` всё ещё указано `order: 2` (конфликт с `monitoring`), тогда как в `module.json` на диске значение уже исправлено на `order: 1`. |

## 7. Известные оговорки

- Данные в `registry/index.json` устарели для `slots.sidebar.order` (`2` в реестре против `1` на диске).
- Устаревшие PHP-файлы в `src/Backend/` заменены реализацией `core-go/internal/domains/ims`.

## 8. Связанные руководства

- `panel-core/docs/user/overview-monitoring-ims.md`
- `panel-core/docs/reference/background-workers.md`
- `panel-core/docs/reference/database-migrations.md`
