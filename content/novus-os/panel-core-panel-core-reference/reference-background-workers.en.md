---
id: panel-core-background-workers
cluster: novus-os
category: panel-core-panel-core-reference
order: 30
status: active
version: 0.12.1-dev
title: Background Workers Reference
description: Complete list of the 14 always-started and 2 conditional background workers
  running inside novus-panel.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/reference/background-workers.md
managed_by: sync_private_docs
---
# Background Workers Reference

Verified directly against `core-go/cmd/novus-panel/main.go`. Every worker receives a cancellable `workerCtx` and drains cleanly on `SIGINT` / `SIGTERM` before process exit.

## Always-Started Workers (14)

| # | Worker Name | Owning Service / Method | Purpose |
| ---: | --- | --- | --- |
| 1 | `automatic_scheduler` | `schedulerService.RunAutomaticWorker` | Evaluates cron/scheduled tasks and queues agent commands (license-gated via `VerifyLicense`) |
| 2 | `reinstall_worker` | `instancesService.RunPreservingReinstallWorker` | Advances durable preserving-reinstall workflows and receipts |
| 3 | `restore_drill_worker` | `backupsService.RunAutomaticRestoreDrills` | Executes scheduled backup restore verification drills |
| 4 | `backup_tick` | `backupsService.RunBackupTickWorker` | Dispatches due backup jobs |
| 5 | `retention_purge` | `backupsService.RunRetentionPurgeWorker` | Enforces `BACKUPS_GLOBAL_RETENTION_DAYS` and deletes expired backup artifacts |
| 6 | `instance_schedule_worker` | `instancesService.RunPowerScheduleWorker` | Runs scheduled instance start/stop/restart actions (checks license + `platform.instances.admin`) |
| 7 | `monitor_tick` | `monitoringService.RunProbeTickWorker` | Schedules monitoring probes (`http`, `tcp`, `ping`, `dns`, `a2s`) |
| 8 | `event_worker` | `eventsService.RunWorker` | Processes internal domain events |
| 9 | `event_worker_health` | `eventsService.RunHealthWorker` | Monitors event queue health |
| 10 | `agent_healthcheck_tick` | `agentsService.RunHealthcheckWorker` | Polls registered `novus-agent` nodes for reachability and telemetry freshness |
| 11 | `install_monitor_tick` | `instancesService.RunInstallMonitorWorker` | Tracks in-progress container/instance installations |
| 12 | `instance_cleanup_tick` | `instancesService.RunInstanceCleanupWorker` | Cleans orphaned temporary instance records/state |
| 13 | `console_logs_rotate_tick` | `instancesService.RunConsoleLogsRotateWorker` | Triggers console log rotation |
| 14 | `sd_archiver` | `imsService.RunArchiverWorker` | Archives aged IMS / Service Desk records (`NOVUS_SD_ARCHIVE_MONTHS`) |

## Conditional Workers (2)

| Worker Name | Enabling Environment Variable | Owning Service / Method | Purpose |
| --- | --- | --- | --- |
| `transfer_preparation_worker` | `NOVUS_INSTANCE_TRANSFER_PREPARATION_ENABLED=true` | `instancesService.RunTransferPreparationWorker` | Orchestrates cross-node instance transfer preparation (checks license + `platform.instances.admin`) |
| `runNetworkCycles` | `NOVUS_NETWORK_CYCLE_AGENT_IDS` (non-empty CSV) | `runNetworkCycles(...)` | Periodically synchronizes WAN traffic billing cycles for listed agents |

## Monitoring Workers in Logs

Phase 8 workers emit structured lifecycle logs:

- `background_worker_started` (`worker=<name>`)
- `background_worker_error` (`worker=<name>`, `error=<msg>`)
- `background_worker_stopped` (`worker=<name>`)

Inspect via:

```bash
sudo journalctl -u novus-panel | grep -E "background_worker_|reinstall_worker_|backup_tick|retention_purge" | tail -n 80
```
