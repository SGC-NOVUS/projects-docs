---
id: module-backups-manual
cluster: novus-os
category: modules-modules-backups
order: 40
status: active
version: 1.1.0
title: 'Резервные копии, снимки и Restore Drill — руководство пользователя и оператора'
description: 'Права доступа, пошаговые рабочие процессы, переменные конфигурации и устранение неполадок для модуля backups.'
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/backups/docs/manual.md
managed_by: sync_private_docs
---
# Резервные копии, снимки и Restore Drill — руководство пользователя и оператора

> **Статус:** Активен (Go Control-Plane) · **ID модуля:** `backups` · **Версия:** `1.1.0`

## 1. Обзор

Модуль управляет снимками томов, резервными копиями веб-сайтов и баз данных, планами резервного копирования по расписанию, очисткой по сроку хранения, зашифрованными шлюзами удалённых облачных хранилищ (локальное хранилище и хранилища Zero-Knowledge), подписанными ссылками для скачивания, защитой от удаления (блокировка/разблокировка) и автоматизированными проверками восстановления (Restore Drill).

## 2. Необходимые права доступа и сопоставление ролей

### Активные права среды выполнения Go (миграции `panel-core` `0014`, `0029`, `0042`)

- `platform.backup.read`
- `platform.backup.create` (`admin`, `operator`)
- `platform.backup.restore` (напрямую у `admin`; наследуется ролями `global_admin`/`system_admin`)

> **Примечание о заполнении ролей:** В `0014_novus_id_iam_vfs_baseline_pg18.sql` роль `db_manager` наследует `viewer` и **не получает прямых дополнительных прав**, пока администратор явно не назначит разрешения `platform.database.*`.

### Устаревшие строки, объявленные в `module.json`

- `platform.backups.read`
- `platform.backups.manage`

Критические изменяющие операции могут возвращать HTTP **`423 step_up_required`**, запрашивая повторную проверку TOTP MFA перед повтором запроса.

## 3. Пошаговый рабочий процесс оператора

1. **Настройка хранилища:** Откройте **Ресурсы -> Резервные копии -> Хранилища**. Убедитесь, что локальное хранилище исправно, либо добавьте удалённое назначение S3/SFTP/облака и нажмите **Проверить (Probe)** для подтверждения доступа на чтение и запись.
2. **Создание плана резервного копирования:** Откройте **Планы -> Создать план**. Выберите тип цели (том экземпляра, веб-сайт или база данных), расписание, политику хранения (в пределах `BACKUPS_GLOBAL_RETENTION_DAYS`) и целевое хранилище.
3. **Защита эталонного снимка:** После успешного резервного копирования включите **Блокировку (Lock)** для базовых снимков, которые должны сохраняться при очистке по сроку хранения.
4. **Включение Restore Drill:** Активируйте автоматическую проверку восстановления для промышленных планов и просматривайте результаты проверок в представлении Restore Drill (`GoRestoreDrill.vue`).
5. **Скачивание или восстановление:** Сформируйте временную ссылку для скачивания (`/api/backups/instance/download-url`) или запустите восстановление напрямую для целевого экземпляра, веб-сайта или базы данных.

## 4. Переменные окружения и параметры среды выполнения

- `BACKUPS_GLOBAL_RETENTION_DAYS`
- `NOVUS_BACKUP_DOWNLOAD_SIGNING_KEY`
- `NOVUS_BACKUP_STORAGE_PROVIDER`
- `NOVUS_BACKUP_STORAGE_BUCKET`

## 5. Активные конечные точки Control-Plane (34 пути)

Полные схемы запросов и ответов, а также определения компонентов приведены в [openapi.yaml](openapi.yaml).

| Метод(ы) | Путь | Описание |
| --- | --- | --- |
| `GET` | `/api/backup-plans` | GET /api/backup-plans |
| `POST` | `/api/backup-plans/create` | POST /api/backup-plans/create |
| `POST` | `/api/backup-plans/delete` | POST /api/backup-plans/delete |
| `GET` | `/api/backup-plans/get` | GET /api/backup-plans/get |
| `POST` | `/api/backup-plans/run` | POST /api/backup-plans/run |
| `POST` | `/api/backup-plans/run/queue` | POST /api/backup-plans/run/queue |
| `POST` | `/api/backup-plans/update` | POST /api/backup-plans/update |
| `GET` | `/api/backups` | GET /api/backups |
| `POST` | `/api/backups/artifacts/{artifact_id}/restore-drill` | Проверка архива ZK2 из каталога в изолированной рабочей области |
| `POST`, `GET` | `/api/backups/artifacts/{artifact_id}/webroot-copy` | Восстановление файлов веб-сайта в отдельном локальном каталоге узла |
| `POST` | `/api/backups/db` | POST /api/backups/db |
| `POST` | `/api/backups/db/queue` | POST /api/backups/db/queue |
| `POST` | `/api/backups/delete` | POST /api/backups/delete |
| `GET` | `/api/backups/delivery-runs` | Список последних постоянных запусков резервного копирования |
| `POST` | `/api/backups/dispatch` | POST /api/backups/dispatch |
| `GET` | `/api/backups/download` | GET /api/backups/download |
| `GET`, `POST` | `/api/backups/instance` | GET /api/backups/instance |
| `GET` | `/api/backups/instance/download-url` | GET /api/backups/instance/download-url |
| `POST` | `/api/backups/instance/lock` | POST /api/backups/instance/lock |
| `POST` | `/api/backups/instance/restore` | POST /api/backups/instance/restore |
| `POST` | `/api/backups/instance/unlock` | POST /api/backups/instance/unlock |
| `GET` | `/api/backups/restore-drills/{operation_id}` | Чтение операции проверки ZK2 |
| `POST` | `/api/backups/restore/db` | POST /api/backups/restore/db |
| `POST` | `/api/backups/restore/site` | POST /api/backups/restore/site |
| `POST` | `/api/backups/site` | POST /api/backups/site |
| `POST` | `/api/backups/site/queue` | POST /api/backups/site/queue |
| `GET` | `/api/backups/storages` | GET /api/backups/storages |
| `POST` | `/api/backups/storages/clean` | POST /api/backups/storages/clean |
| `POST` | `/api/backups/storages/create` | POST /api/backups/storages/create |
| `POST` | `/api/backups/storages/delete` | POST /api/backups/storages/delete |
| `POST` | `/api/backups/storages/oauth-init` | POST /api/backups/storages/oauth-init |
| `POST` | `/api/backups/storages/probe` | POST /api/backups/storages/probe |
| `POST` | `/api/backups/storages/ssh-keygen` | POST /api/backups/storages/ssh-keygen |
| `POST` | `/api/backups/storages/update` | POST /api/backups/storages/update |

## 6. Устранение неполадок

| Симптом / Ошибка | Решение |
| --- | --- |
| Резервное копирование остаётся в очереди / не запускается | Убедитесь, что `novus-agent` находится в сети, а `NOVUS_AGENT_PANEL_URL` и общий секрет/токен настроены так, чтобы `panel_command_worker` анонсировал `backup.dispatch.durable.v1`. |
| Ссылка для скачивания отклонена или истекла | Проверьте согласованность `NOVUS_BACKUP_DOWNLOAD_SIGNING_KEY` между перезапусками и запросите новую ссылку для скачивания. |
| Сбой Restore Drill | Проверьте `journalctl -u novus-panel | grep restore_drill_worker`, наличие свободного места на диске целевого узла и успешное прохождение проверки хранилища (Probe). |
| Политика хранения не удалила снимок | Проверьте, не заблокирован ли снимок (`instance/lock`); заблокированные снимки намеренно исключаются из `retention_purge`. |

## 7. Известные особенности и ограничения

- В архиве релиза `releases/backups/1.1.0/` отсутствует файл подписи `.sig.json`; повторно подпишите релиз перед включением `MODULES_REQUIRE_PLUGIN_SIGNATURES=1`.
- В `registry/index.json` всё ещё указана версия `1.0.0`, тогда как в `module.json` на диске указана `1.1.0`.
- Устаревшие PHP-файлы в `src/Backend/` заменены реализацией `panel-core/core-go/internal/domains/backups`.

## 8. Связанные руководства

- `panel-core/docs/user/resources-workflows.md`
- `panel-core/docs/operators/databases-and-dr.md`
- `panel-core/docs/reference/background-workers.md`
