---
id: panel-core-background-workers
cluster: novus-os
category: panel-core-panel-core-reference
order: 30
status: active
version: 0.12.1-dev
title: Справочник фоновых обработчиков (воркеров)
description: Полный список из 14 постоянно запускаемых и 2 условных фоновых обработчиков, работающих внутри novus-panel.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/reference/background-workers.md
managed_by: sync_private_docs
---
# Справочник фоновых обработчиков (воркеров)

Проверено непосредственно по файлу `core-go/cmd/novus-panel/main.go`. Каждый фоновый обработчик получает отменяемый контекст `workerCtx` и корректно завершает работу при получении `SIGINT` / `SIGTERM` до выхода из процесса.

## Постоянно запускаемые обработчики (14)

| # | Имя обработчика | Владеющая служба / метод | Назначение |
| ---: | --- | --- | --- |
| 1 | `automatic_scheduler` | `schedulerService.RunAutomaticWorker` | Вычисляет cron/запланированные задачи и ставит команды агента в очередь (ограничено лицензией через `VerifyLicense`) |
| 2 | `reinstall_worker` | `instancesService.RunPreservingReinstallWorker` | Продвигает надёжные рабочие процессы Preserving Reinstall и квитанции |
| 3 | `restore_drill_worker` | `backupsService.RunAutomaticRestoreDrills` | Выполняет запланированные проверки восстановления резервных копий (Restore Drill) |
| 4 | `backup_tick` | `backupsService.RunBackupTickWorker` | Отправляет на выполнение наступившие задания резервного копирования |
| 5 | `retention_purge` | `backupsService.RunRetentionPurgeWorker` | Применяет политику `BACKUPS_GLOBAL_RETENTION_DAYS` и удаляет просроченные артефакты резервных копий |
| 6 | `instance_schedule_worker` | `instancesService.RunPowerScheduleWorker` | Выполняет запланированные действия запуска/остановки/перезапуска экземпляров (проверяет лицензию + `platform.instances.admin`) |
| 7 | `monitor_tick` | `monitoringService.RunProbeTickWorker` | Планирует проверки мониторинга (`http`, `tcp`, `ping`, `dns`, `a2s`) |
| 8 | `event_worker` | `eventsService.RunWorker` | Обрабатывает внутренние доменные события |
| 9 | `event_worker_health` | `eventsService.RunHealthWorker` | Отслеживает состояние очереди событий |
| 10 | `agent_healthcheck_tick` | `agentsService.RunHealthcheckWorker` | Опрашивает зарегистрированные узлы `novus-agent` на предмет доступности и актуальности телеметрии |
| 11 | `install_monitor_tick` | `instancesService.RunInstallMonitorWorker` | Отслеживает текущие установки контейнеров/экземпляров |
| 12 | `instance_cleanup_tick` | `instancesService.RunInstanceCleanupWorker` | Очищает осиротевшие временные записи/состояния экземпляров |
| 13 | `console_logs_rotate_tick` | `instancesService.RunConsoleLogsRotateWorker` | Запускает ротацию журналов консоли |
| 14 | `sd_archiver` | `imsService.RunArchiverWorker` | Архивирует устаревшие записи IMS / Service Desk (`NOVUS_SD_ARCHIVE_MONTHS`) |

## Условные обработчики (2)

| Имя обработчика | Включающая переменная среды | Владеющая служба / метод | Назначение |
| --- | --- | --- | --- |
| `transfer_preparation_worker` | `NOVUS_INSTANCE_TRANSFER_PREPARATION_ENABLED=true` | `instancesService.RunTransferPreparationWorker` | Координирует подготовку переноса экземпляра между узлами (проверяет лицензию + `platform.instances.admin`) |
| `runNetworkCycles` | `NOVUS_NETWORK_CYCLE_AGENT_IDS` (непустой CSV) | `runNetworkCycles(...)` | Периодически синхронизирует циклы учёта трафика WAN для указанных агентов |

## Мониторинг обработчиков в журналах

Обработчики фазы 8 записывают структурированные журналы жизненного цикла:

- `background_worker_started` (`worker=<name>`)
- `background_worker_error` (`worker=<name>`, `error=<msg>`)
- `background_worker_stopped` (`worker=<name>`)

Просмотр журналов:

```bash
sudo journalctl -u novus-panel | grep -E "background_worker_|reinstall_worker_|backup_tick|retention_purge" | tail -n 80
```
