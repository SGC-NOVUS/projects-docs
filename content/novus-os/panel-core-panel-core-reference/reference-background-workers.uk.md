---
id: panel-core-background-workers
cluster: novus-os
category: panel-core-panel-core-reference
order: 30
status: active
version: 0.12.1-dev
title: Довідник фонових обробників (воркерів)
description: Повний перелік із 14 постійно запусканих і 2 умовних фонових обробників, що працюють усередині novus-panel.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/reference/background-workers.md
managed_by: sync_private_docs
---
# Довідник фонових обробників (воркерів)

Перевірено безпосередньо за файлом `core-go/cmd/novus-panel/main.go`. Кожен фоновий обробник отримує контекст із можливістю скасування `workerCtx` та коректно завершує роботу за сигналу `SIGINT` / `SIGTERM` до виходу з процесу.

## Постійно запускані обробники (14)

| # | Ім'я обробника | Служба-власник / метод | Призначення |
| ---: | --- | --- | --- |
| 1 | `automatic_scheduler` | `schedulerService.RunAutomaticWorker` | Обчислює cron/заплановані завдання та ставить команди агента в чергу (обмежено ліцензією через `VerifyLicense`) |
| 2 | `reinstall_worker` | `instancesService.RunPreservingReinstallWorker` | Просуває надійні робочі процеси Preserving Reinstall і квитанції |
| 3 | `restore_drill_worker` | `backupsService.RunAutomaticRestoreDrills` | Виконує заплановані перевірки відновлення резервних копій (Restore Drill) |
| 4 | `backup_tick` | `backupsService.RunBackupTickWorker` | Надсилає на виконання завдання резервного копіювання, строк яких настав |
| 5 | `retention_purge` | `backupsService.RunRetentionPurgeWorker` | Застосовує політику `BACKUPS_GLOBAL_RETENTION_DAYS` і видаляє прострочені артефакти резервних копій |
| 6 | `instance_schedule_worker` | `instancesService.RunPowerScheduleWorker` | Виконує заплановані дії запуску/зупинки/перезапуску екземплярів (перевіряє ліцензію + `platform.instances.admin`) |
| 7 | `monitor_tick` | `monitoringService.RunProbeTickWorker` | Планує перевірки моніторингу (`http`, `tcp`, `ping`, `dns`, `a2s`) |
| 8 | `event_worker` | `eventsService.RunWorker` | Обробляє внутрішні доменні події |
| 9 | `event_worker_health` | `eventsService.RunHealthWorker` | Відстежує стан черги подій |
| 10 | `agent_healthcheck_tick` | `agentsService.RunHealthcheckWorker` | Опитує зареєстровані вузли `novus-agent` щодо доступності та актуальності телеметрії |
| 11 | `install_monitor_tick` | `instancesService.RunInstallMonitorWorker` | Відстежує поточні встановлення контейнерів/екземплярів |
| 12 | `instance_cleanup_tick` | `instancesService.RunInstanceCleanupWorker` | Очищує осиротілі тимчасові записи/стани екземплярів |
| 13 | `console_logs_rotate_tick` | `instancesService.RunConsoleLogsRotateWorker` | Запускає ротацію журналів консолі |
| 14 | `sd_archiver` | `imsService.RunArchiverWorker` | Архівує застарілі записи IMS / Service Desk (`NOVUS_SD_ARCHIVE_MONTHS`) |

## Умовні обробники (2)

| Ім'я обробника | Змінна середовища для ввімкнення | Служба-власник / метод | Призначення |
| --- | --- | --- | --- |
| `transfer_preparation_worker` | `NOVUS_INSTANCE_TRANSFER_PREPARATION_ENABLED=true` | `instancesService.RunTransferPreparationWorker` | Координує підготовку перенесення екземпляра між вузлами (перевіряє ліцензію + `platform.instances.admin`) |
| `runNetworkCycles` | `NOVUS_NETWORK_CYCLE_AGENT_IDS` (непорожній CSV) | `runNetworkCycles(...)` | Періодично синхронізує цикли обліку трафіку WAN для зазначених агентів |

## Моніторинг обробників у журналах

Обробники фази 8 записують структуровані журнали життєвого циклу:

- `background_worker_started` (`worker=<name>`)
- `background_worker_error` (`worker=<name>`, `error=<msg>`)
- `background_worker_stopped` (`worker=<name>`)

Перегляд журналів:

```bash
sudo journalctl -u novus-panel | grep -E "background_worker_|reinstall_worker_|backup_tick|retention_purge" | tail -n 80
```
