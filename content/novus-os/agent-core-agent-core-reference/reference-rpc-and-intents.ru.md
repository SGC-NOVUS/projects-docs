---
id: agent-core-rpc-intents-reference
cluster: novus-os
category: agent-core-agent-core-reference
order: 50
status: active
version: 0.8.1-dev
title: "Справочник gRPC RPC и подписанных намерений"
description: "Полный каталог всех 5 сервисов gRPC (143 RPC) и всех подписанных методов ExecuteWebsiteIntent, реализованных в novus-agent v0.8.1-dev."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/REFERENCE_RPC_AND_INTENTS.md
managed_by: sync_private_docs
---
# Справочник gRPC RPC и подписанных намерений

Этот справочник сгенерирован непосредственно из `proto/*.proto` и `internal/grpcserver/signed_*.go` для версии `v0.8.1-dev`.

## Проверка работоспособности gRPC (`grpc.health.v1.Health`)

Неподписанное исключение для проверок готовности. Возвращает `SERVING` для `""` (пустое имя сервиса), а также для зарегистрированных имен сервисов и устаревших псевдонимов (`novus.agent.v1.*`, `novus.v1.*`, `novus.runtime.v1.*`).

## Зарегистрированные сервисы gRPC (`package novus.agent.v1`)

| Сервис | Файл Proto | RPC в Proto | Реализовано | Статус |
| --- | --- | ---: | ---: | --- |
| `NovusAgent` | `proto/novus.proto` | 31 | 31 | Полностью реализовано |
| `InstanceService` | `proto/novus.proto` | 24 | 24 | Полностью реализовано |
| `BackupService` | `proto/novus.proto` | 4 | 4 | Полностью реализовано |
| `NovusRuntimeSurface` | `proto/novus_runtime_surface.proto` | 78 | 78 | Полностью реализовано |
| `NovusFileSystem` | `proto/novus_fs.proto` | 6 | 1 | **Зарегистрирован; только `ReadFileStream`** (5 RPC возвращают `Unimplemented`) |

### `NovusAgent` (`proto/novus.proto`)

| RPC | Запрос | Ответ | Статус |
| --- | --- | --- | --- |
| `AgentTelemetry` | `AgentTelemetryRequest` | `AgentTelemetryResponse` | Реализовано |
| `NetworkDiagnose` | `NetworkDiagnoseRequest` | `NetworkDiagnoseResponse` | Реализовано |
| `NetworkRemediatePlan` | `NetworkRemediatePlanRequest` | `NetworkRemediatePlanResponse` | Реализовано |
| `NetworkRemediateApply` | `NetworkRemediateApplyRequest` | `NetworkRemediateApplyResponse` | Реализовано |
| `NetworkRemediateRollback` | `NetworkRemediateRollbackRequest` | `NetworkRemediateRollbackResponse` | Реализовано |
| `DockerManager` | `DockerManagerRequest` | `DockerManagerResponse` | Реализовано |
| `PtyStream` | `stream PtyStreamFrame` | `stream PtyStreamFrame` | Реализовано |
| `RotateMasterSecret` | `RotateMasterSecretRequest` | `RotateMasterSecretResponse` | Реализовано |
| `PairNode` | `PairNodeRequest` | `PairNodeResponse` | Реализовано |
| `UnclaimNode` | `UnclaimNodeRequest` | `UnclaimNodeResponse` | Реализовано |
| `UpdateAgent` | `UpdateAgentRequest` | `UpdateAgentResponse` | Реализовано |
| `GetOsLifecycleStatus` | `NodeOsRequest` | `OsLifecycleReport` | Реализовано |
| `ApplyOsUpdates` | `ApplyUpdatesRequest` | `stream OsTaskLogChunk` | Реализовано |
| `RunMajorDistroUpgrade` | `MajorUpgradeRequest` | `stream OsTaskLogChunk` | Реализовано |
| `CreateOsSnapshot` | `CreateSnapshotRequest` | `stream OsTaskLogChunk` | Реализовано |
| `RestoreOsSnapshot` | `RestoreSnapshotRequest` | `stream OsTaskLogChunk` | Реализовано |
| `ListOsSnapshots` | `NodeRequest` | `OsSnapshotsList` | Реализовано |
| `DeleteOsSnapshot` | `DeleteSnapshotRequest` | `OperationStatus` | Реализовано |
| `GetHostRuntimes` | `NodeRequest` | `HostRuntimesReport` | Реализовано |
| `GetInstalledPackages` | `PackagesQueryRequest` | `PackagesListResponse` | Реализовано |
| `GetMaintenanceHealth` | `NodeRequest` | `MaintenanceHealthReport` | Реализовано |
| `ExecuteMaintenanceAction` | `MaintenanceActionRequest` | `stream OsTaskLogChunk` | Реализовано |
| `ManageUbuntuPro` | `UbuntuProRequest` | `UbuntuProResponse` | Реализовано |
| `SetUpdateSchedulePolicy` | `UpdatePolicyRequest` | `OperationStatus` | Реализовано |
| `GetNetworkUsageReport` | `NodeNetworkUsageRequest` | `NodeNetworkUsageReport` | Реализовано |
| `InitializeNetworkCycle` | `NodeNetworkUsageRequest` | `NodeNetworkUsageReport` | Реализовано |
| `ReconfigureNetworkCycle` | `ReconfigureNetworkCycleRequest` | `NodeNetworkUsageReport` | Реализовано |
| `GetWanTrafficDeltas` | `GetWanTrafficDeltasRequest` | `WanTrafficDeltasResponse` | Реализовано |
| `ExecuteWebsiteIntent` | `WebsiteIntentRequest` | `WebsiteIntentResponse` | Реализовано |
| `ReadDatabaseArtifact` | `DatabaseArtifactHeader` | `stream DatabaseArtifactChunk` | Реализовано |
| `RestoreDatabaseArtifact` | `stream DatabaseArtifactUpload` | `DatabaseArtifactReceipt` | Реализовано |
### `InstanceService` (`proto/novus.proto`)

| RPC | Запрос | Ответ | Статус |
| --- | --- | --- | --- |
| `CreateInstance` | `CreateInstanceRequest` | `stream CreateInstanceProgress` | Реализовано |
| `CreateInstalledInstance` | `CreateInstalledInstanceRequest` | `stream CreateInstanceProgress` | Реализовано |
| `ReinstallInstance` | `ReinstallInstanceRequest` | `stream CreateInstanceProgress` | Реализовано |
| `PreflightPreservingReinstall` | `PreflightPreservingReinstallRequest` | `PreflightPreservingReinstallResponse` | Реализовано |
| `GetPreservingReinstallReceipt` | `GetPreservingReinstallReceiptRequest` | `GetPreservingReinstallReceiptResponse` | Реализовано |
| `AcceptPreservingReinstall` | `AcceptPreservingReinstallRequest` | `GetPreservingReinstallReceiptResponse` | Реализовано |
| `ExecutePreservingReinstall` | `ExecutePreservingReinstallRequest` | `PreservingReinstallResult` | Реализовано |
| `GetPreservingReinstallResult` | `GetPreservingReinstallResultRequest` | `PreservingReinstallResult` | Реализовано |
| `FinalizePreservingReinstall` | `FinalizePreservingReinstallRequest` | `FinalizePreservingReinstallResponse` | Реализовано |
| `ExportInstanceTransferSource` | `ExportInstanceTransferSourceRequest` | `stream InstanceTransferSourceFrame` | Реализовано |
| `StageInstanceTransferDestination` | `stream InstanceTransferDestinationFrame` | `InstanceTransferDestinationReceipt` | Реализовано |
| `GetInstanceTransferDestination` | `ObserveInstanceTransferDestinationRequest` | `InstanceTransferDestinationReceipt` | Реализовано |
| `PublishInstanceTransferVolume` | `PublishInstanceTransferVolumeRequest` | `InstanceTransferDestinationReceipt` | Реализовано |
| `GetPublishedInstanceTransferVolume` | `ObservePublishedInstanceTransferVolumeRequest` | `InstanceTransferDestinationReceipt` | Реализовано |
| `InspectInstanceTransferSource` | `InspectInstanceTransferSourceRequest` | `InstanceTransferProfile` | Реализовано |
| `PrepareInstanceTransferContainer` | `PrepareInstanceTransferContainerRequest` | `InstanceTransferContainerReceipt` | Реализовано |
| `GetPreparedInstanceTransferContainer` | `ObservePreparedInstanceTransferContainerRequest` | `InstanceTransferContainerReceipt` | Реализовано |
| `ActivateInstanceTransferContainer` | `ActivateInstanceTransferContainerRequest` | `InstanceTransferContainerReceipt` | Реализовано |
| `GetRunningInstanceTransferContainer` | `ObserveRunningInstanceTransferContainerRequest` | `InstanceTransferContainerReceipt` | Реализовано |
| `CheckInstanceTransferActivation` | `CheckInstanceTransferActivationRequest` | `InstanceTransferContainerReceipt` | Реализовано |
| `ApplyInstanceTransferReturn` | `ApplyInstanceTransferReturnRequest` | `InstanceTransferDestinationReceipt` | Реализовано |
| `GetAppliedInstanceTransferReturn` | `ObserveAppliedInstanceTransferReturnRequest` | `InstanceTransferDestinationReceipt` | Реализовано |
| `CheckPorts` | `CheckPortsRequest` | `CheckPortsResponse` | Реализовано |
| `AllocatePorts` | `AllocatePortsRequest` | `AllocatePortsResponse` | Реализовано |
### `BackupService` (`proto/novus.proto`)

| RPC | Запрос | Ответ | Статус |
| --- | --- | --- | --- |
| `CreateBackup` | `CreateBackupRequest` | `stream BackupProgress` | Реализовано |
| `RestoreBackup` | `RestoreBackupRequest` | `stream BackupProgress` | Реализовано |
| `DeleteBackup` | `DeleteBackupRequest` | `DeleteBackupResponse` | Реализовано |
| `ListBackups` | `ListBackupsRequest` | `ListBackupsResponse` | Реализовано |

### `NovusFileSystem` (`proto/novus_fs.proto`)

| RPC | Запрос | Ответ | Статус |
| --- | --- | --- | --- |
| `ListDirectory` | `ListDirectoryRequest` | `ListDirectoryResponse` | **Нереализованная заглушка** |
| `GetFileInfo` | `GetFileInfoRequest` | `GetFileInfoResponse` | **Нереализованная заглушка** |
| `DeleteFile` | `DeleteFileRequest` | `DeleteFileResponse` | **Нереализованная заглушка** |
| `SetPermissions` | `SetPermissionsRequest` | `SetPermissionsResponse` | **Нереализованная заглушка** |
| `ReadFileStream` | `ReadFileStreamRequest` | `stream ReadFileStreamResponse` | Реализовано |
| `WriteFileStream` | `stream WriteFileStreamRequest` | `WriteFileStreamResponse` | **Нереализованная заглушка** |

### `NovusRuntimeSurface` (`proto/novus_runtime_surface.proto`)

| RPC | Запрос | Ответ | Статус |
| --- | --- | --- | --- |
| `HostInfo` | `HostInfoRequest` | `HostInfoResponse` | Реализовано |
| `RuntimeContainers` | `RuntimeContainersRequest` | `RuntimeContainersResponse` | Реализовано |
| `RuntimeNodeCapabilities` | `RuntimeNodeCapabilitiesRequest` | `RuntimeNodeCapabilitiesResponse` | Реализовано |
| `RuntimeNodeHealth` | `RuntimeNodeHealthRequest` | `RuntimeNodeHealthResponse` | Реализовано |
| `RuntimePlacementDryRun` | `RuntimePlacementDryRunRequest` | `RuntimePlacementDryRunResponse` | Реализовано |
| `RuntimePlacementCommit` | `RuntimePlacementCommitRequest` | `RuntimePlacementCommitResponse` | Реализовано |
| `RuntimePlacementFederationDispatch` | `RuntimePlacementFederationDispatchRequest` | `RuntimePlacementFederationDispatchResponse` | Реализовано |
| `RuntimePlacementFederationDispatchPlan` | `RuntimePlacementFederationDispatchPlanRequest` | `RuntimePlacementFederationDispatchPlanResponse` | Реализовано |
| `RuntimePlacementFederationDispatchDeliver` | `RuntimePlacementFederationDispatchDeliverRequest` | `RuntimePlacementFederationDispatchDeliverResponse` | Реализовано |
| `RuntimePlacementFederationDispatchAck` | `RuntimePlacementFederationDispatchAckRequest` | `RuntimePlacementFederationDispatchAckResponse` | Реализовано |
| `RuntimePlacementFederationDispatchInspect` | `RuntimePlacementFederationDispatchInspectRequest` | `RuntimePlacementFederationDispatchInspectResponse` | Реализовано |
| `RuntimePlacementReservationsList` | `RuntimePlacementReservationsListRequest` | `RuntimePlacementReservationsListResponse` | Реализовано |
| `RuntimePlacementRelease` | `RuntimePlacementReleaseRequest` | `RuntimePlacementReleaseResponse` | Реализовано |
| `RuntimeNodeMaintenanceSet` | `RuntimeNodeMaintenanceSetRequest` | `RuntimeNodeMaintenanceSetResponse` | Реализовано |
| `RuntimeInventory` | `RuntimeInventoryRequest` | `RuntimeInventoryResponse` | Реализовано |
| `RuntimeNetworkPortIntentsPlan` | `RuntimeNetworkPortIntentsPlanRequest` | `RuntimeNetworkPortIntentsPlanResponse` | Реализовано |
| `RuntimeNetworkPortIntentsApply` | `RuntimeNetworkPortIntentsApplyRequest` | `RuntimeNetworkPortIntentsApplyResponse` | Реализовано |
| `RuntimeNetworkTransactionsList` | `RuntimeNetworkTransactionsListRequest` | `RuntimeNetworkTransactionsListResponse` | Реализовано |
| `RuntimeNetworkTransactionInspect` | `RuntimeNetworkTransactionInspectRequest` | `RuntimeNetworkTransactionInspectResponse` | Реализовано |
| `RuntimeNetworkBlocklistAdd` | `RuntimeNetworkBlocklistAddRequest` | `RuntimeNetworkPolicyOperationResponse` | Реализовано |
| `RuntimeNetworkBlocklistRemove` | `RuntimeNetworkBlocklistRemoveRequest` | `RuntimeNetworkPolicyOperationResponse` | Реализовано |
| `RuntimeNetworkBlocklistList` | `RuntimeNetworkBlocklistListRequest` | `RuntimeNetworkBlocklistListResponse` | Реализовано |
| `RuntimeVmList` | `RuntimeVmListRequest` | `RuntimeVmListResponse` | Реализовано |
| `RuntimeVmInspect` | `RuntimeVmInspectRequest` | `RuntimeVmInspectResponse` | Реализовано |
| `RuntimeVmConsoleMetadata` | `RuntimeVmConsoleMetadataRequest` | `RuntimeVmConsoleMetadataResponse` | Реализовано |
| `RuntimeVmStart` | `RuntimeVmStartRequest` | `RuntimeVmOperationResponse` | Реализовано |
| `RuntimeVmStop` | `RuntimeVmStopRequest` | `RuntimeVmOperationResponse` | Реализовано |
| `RuntimeVmForceStop` | `RuntimeVmForceStopRequest` | `RuntimeVmOperationResponse` | Реализовано |
| `RuntimeVmReboot` | `RuntimeVmRebootRequest` | `RuntimeVmOperationResponse` | Реализовано |
| `RuntimeVmResize` | `RuntimeVmResizeRequest` | `RuntimeVmOperationResponse` | Реализовано |
| `RuntimeVmCreate` | `RuntimeVmCreateRequest` | `RuntimeVmOperationResponse` | Реализовано |
| `RuntimeVmClone` | `RuntimeVmCloneRequest` | `RuntimeVmOperationResponse` | Реализовано |
| `RuntimeVmSnapshotCreate` | `RuntimeVmSnapshotCreateRequest` | `RuntimeVmOperationResponse` | Реализовано |
| `RuntimeVmSnapshotRestore` | `RuntimeVmSnapshotRestoreRequest` | `RuntimeVmOperationResponse` | Реализовано |
| `RuntimeVmSnapshotList` | `RuntimeVmSnapshotListRequest` | `RuntimeVmSnapshotListResponse` | Реализовано |
| `RuntimeVmSnapshotDelete` | `RuntimeVmSnapshotDeleteRequest` | `RuntimeVmOperationResponse` | Реализовано |
| `RuntimeVmDelete` | `RuntimeVmDeleteRequest` | `RuntimeVmOperationResponse` | Реализовано |
| `RuntimeComposeProjectsList` | `RuntimeComposeProjectsListRequest` | `RuntimeComposeProjectsListResponse` | Реализовано |
| `RuntimeComposeProjectInspect` | `RuntimeComposeProjectInspectRequest` | `RuntimeComposeProjectInspectResponse` | Реализовано |
| `RuntimeComposeProjectUp` | `RuntimeComposeProjectUpRequest` | `RuntimeComposeOperationResponse` | Реализовано |
| `RuntimeComposeProjectDown` | `RuntimeComposeProjectDownRequest` | `RuntimeComposeOperationResponse` | Реализовано |
| `RuntimeComposeServiceRestart` | `RuntimeComposeServiceRestartRequest` | `RuntimeComposeOperationResponse` | Реализовано |
| `RuntimeComposeProjectPull` | `RuntimeComposeProjectPullRequest` | `RuntimeComposeOperationResponse` | Реализовано |
| `RuntimeComposeProjectValidate` | `RuntimeComposeProjectValidateRequest` | `RuntimeComposeProjectValidateResponse` | Реализовано |
| `RuntimeComposeProjectHealth` | `RuntimeComposeProjectHealthRequest` | `RuntimeComposeProjectHealthResponse` | Реализовано |
| `RuntimeComposeProjectLogsTail` | `RuntimeComposeProjectLogsTailRequest` | `RuntimeComposeProjectLogsTailResponse` | Реализовано |
| `RuntimeComposeProjectAdopt` | `RuntimeComposeProjectAdoptRequest` | `RuntimeComposeProjectAdoptResponse` | Реализовано |
| `VfsList` | `VfsListRequest` | `VfsListResponse` | Реализовано |
| `VfsStat` | `VfsStatRequest` | `VfsStatResponse` | Реализовано |
| `VfsRead` | `VfsReadRequest` | `VfsReadResponse` | Реализовано |
| `VfsWrite` | `VfsWriteRequest` | `VfsOperationResponse` | Реализовано |
| `VfsDelete` | `VfsDeleteRequest` | `VfsOperationResponse` | Реализовано |
| `VfsChmod` | `VfsChmodRequest` | `VfsOperationResponse` | Реализовано |
| `VfsMove` | `VfsMoveRequest` | `VfsOperationResponse` | Реализовано |
| `VfsCopy` | `VfsCopyRequest` | `VfsOperationResponse` | Реализовано |
| `VfsMkdir` | `VfsMkdirRequest` | `VfsOperationResponse` | Реализовано |
| `VfsCompress` | `VfsCompressRequest` | `VfsOperationResponse` | Реализовано |
| `VfsExtract` | `VfsExtractRequest` | `VfsOperationResponse` | Реализовано |
| `VfsUploadInit` | `VfsUploadInitRequest` | `VfsUploadInitResponse` | Реализовано |
| `VfsUploadChunk` | `VfsUploadChunkRequest` | `VfsUploadChunkResponse` | Реализовано |
| `VfsUploadFinalize` | `VfsUploadFinalizeRequest` | `VfsOperationResponse` | Реализовано |
| `RuntimeContainerInspect` | `RuntimeContainerInspectRequest` | `RuntimeContainerInspectResponse` | Реализовано |
| `RuntimeContainerStats` | `RuntimeContainerStatsRequest` | `RuntimeContainerStatsResponse` | Реализовано |
| `RuntimeContainerCreate` | `RuntimeContainerCreateRequest` | `RuntimeContainerCreateResponse` | Реализовано |
| `RuntimeContainerRemove` | `RuntimeContainerRemoveRequest` | `RuntimeContainerRemoveResponse` | Реализовано |
| `RuntimeContainerPower` | `RuntimeContainerPowerRequest` | `RuntimeContainerPowerResponse` | Реализовано |
| `RuntimeImages` | `RuntimeImagesRequest` | `RuntimeImagesResponse` | Реализовано |
| `RuntimeImageRemove` | `RuntimeImageRemoveRequest` | `RuntimeImageRemoveResponse` | Реализовано |
| `RuntimeImagePrune` | `RuntimeImagePruneRequest` | `RuntimeImagePruneResponse` | Реализовано |
| `ContainerFsList` | `ContainerFsListRequest` | `ContainerFsListResponse` | Реализовано |
| `ContainerFsRead` | `ContainerFsReadRequest` | `ContainerFsReadResponse` | Реализовано |
| `ContainerFsWrite` | `ContainerFsWriteRequest` | `VfsOperationResponse` | Реализовано |
| `ContainerFsMkdir` | `ContainerFsMkdirRequest` | `VfsOperationResponse` | Реализовано |
| `ContainerFsDelete` | `ContainerFsDeleteRequest` | `VfsOperationResponse` | Реализовано |
| `ContainerFsRename` | `ContainerFsRenameRequest` | `VfsOperationResponse` | Реализовано |
| `ContainerFsPull` | `ContainerFsPullRequest` | `stream ContainerFsPullProgress` | Реализовано |
| `WebsiteSslCertificates` | `WebsiteSslCertificatesRequest` | `WebsiteSslCertificatesResponse` | Реализовано |
| `WebsiteSslCertificate` | `WebsiteSslCertificateRequest` | `WebsiteSslCertificateResponse` | Реализовано |

## Каталог подписанных методов `ExecuteWebsiteIntent`

Всего уникальных строк методов намерений, обнаруженных в `internal/grpcserver/signed_*.go` и `website_intent.go`: **167**.

> **Граница безопасности:** все методы требуют аутентифицированного gRPC с подписью HMAC (`x-panel-uuid`, `x-request-timestamp`, `x-signature`). `database.artifact.read` и `database.artifact.restore_copy` дополнительно требуют проверенного клиентского сертификата TLS (mTLS). `matrix.deploy` **разрешен** в подписанном gRPC (`ipc_policy.go`) и запрещен только в неподписанном Unix IPC.

### `backup.*` (7)

| Метод | Файл обработчика |
| --- | --- |
| `backup.db.delete` | `internal/grpcserver/signed_backup_ops.go` |
| `backup.dispatch` | `internal/grpcserver/signed_cloud_write.go` |
| `backup.download` | `internal/grpcserver/signed_backup_ops.go` |
| `backup.purge` | `internal/grpcserver/signed_backup_ops.go` |
| `backup.restore_drill` | `internal/grpcserver/signed_cloud_write.go` |
| `backup.restore_webroot_copy` | `internal/grpcserver/signed_cloud_write.go` |
| `backup.snapshot` | `internal/grpcserver/signed_backup_ops.go` |

### `cloudflare.*` (5)

| Метод | Файл обработчика |
| --- | --- |
| `cloudflare.delete_record` | `internal/grpcserver/signed_phase10_websites.go` |
| `cloudflare.get_records` | `internal/grpcserver/signed_cloud_write.go` |
| `cloudflare.toggle_proxy` | `internal/grpcserver/signed_cloud_write.go` |
| `cloudflare.upsert_record` | `internal/grpcserver/signed_phase10_websites.go` |
| `cloudflare.verify` | `internal/grpcserver/signed_cloud_write.go` |

### `cron.*` (3)

| Метод | Файл обработчика |
| --- | --- |
| `cron.job.add` | `internal/grpcserver/signed_host_write.go` |
| `cron.job.update` | `internal/grpcserver/signed_host_write.go` |
| `cron.list` | `internal/grpcserver/signed_privileged_intent.go` |

### `database.*` (18)

| Метод | Файл обработчика |
| --- | --- |
| `database.artifact.read` | `internal/grpcserver/website_intent.go` |
| `database.artifact.restore_copy` | `internal/grpcserver/website_intent.go` |
| `database.create` | `internal/grpcserver/signed_database_admin.go` |
| `database.drop` | `internal/grpcserver/signed_database_admin.go` |
| `database.export` | `internal/grpcserver/signed_database_admin.go` |
| `database.flush` | `internal/grpcserver/signed_database_admin.go` |
| `database.grant` | `internal/grpcserver/signed_database_admin.go` |
| `database.grants` | `internal/grpcserver/signed_database_admin.go` |
| `database.list` | `internal/grpcserver/signed_runtime_read.go` |
| `database.migrate` | `internal/grpcserver/signed_privileged_intent.go` |
| `database.restore` | `internal/grpcserver/signed_database_admin.go` |
| `database.restore.copy` | `internal/grpcserver/signed_database_admin.go` |
| `database.revoke` | `internal/grpcserver/signed_database_admin.go` |
| `database.tables` | `internal/grpcserver/signed_database_admin.go` |
| `database.user.create` | `internal/grpcserver/signed_database_admin.go` |
| `database.user.drop` | `internal/grpcserver/signed_database_admin.go` |
| `database.user.password` | `internal/grpcserver/signed_database_admin.go` |
| `database.users` | `internal/grpcserver/signed_database_admin.go` |

### `fail2ban.*` (3)

| Метод | Файл обработчика |
| --- | --- |
| `fail2ban.jail` | `internal/grpcserver/signed_privileged_intent.go` |
| `fail2ban.jails` | `internal/grpcserver/signed_privileged_intent.go` |
| `fail2ban.unban` | `internal/grpcserver/signed_host_write.go` |

### `firewall.*` (5)

| Метод | Файл обработчика |
| --- | --- |
| `firewall.disable` | `internal/grpcserver/signed_host_write.go` |
| `firewall.enable` | `internal/grpcserver/signed_host_write.go` |
| `firewall.rule.add` | `internal/grpcserver/signed_host_write.go` |
| `firewall.rule.delete` | `internal/grpcserver/signed_host_write.go` |
| `firewall.status` | `internal/grpcserver/signed_privileged_intent.go` |

### `host.*` (3)

| Метод | Файл обработчика |
| --- | --- |
| `host.docker.install` | `internal/grpcserver/signed_instance_container.go` |
| `host.docker.status` | `internal/grpcserver/signed_instance_container.go` |
| `host.storage.cleanup` | `internal/grpcserver/signed_instance_container.go` |

### `instance.*` (7)

| Метод | Файл обработчика |
| --- | --- |
| `instance.container.logs` | `internal/grpcserver/signed_instance_container.go` |
| `instance.container.logs_rotate` | `internal/grpcserver/signed_instance_container.go` |
| `instance.container.state` | `internal/grpcserver/signed_instance_container.go` |
| `instance.files.pull` | `internal/grpcserver/signed_instance_container.go` |
| `instance.gateways.fix_permissions` | `internal/grpcserver/signed_instance_container.go` |
| `instance.image.rebuild` | `internal/grpcserver/signed_instance_container.go` |
| `instance.volume.unbound` | `internal/grpcserver/signed_instance_container.go` |

### `instance_backup.*` (5)

| Метод | Файл обработчика |
| --- | --- |
| `instance_backup.create` | `internal/grpcserver/signed_backup_ops.go` |
| `instance_backup.delete` | `internal/grpcserver/signed_backup_ops.go` |
| `instance_backup.list` | `internal/grpcserver/signed_backup_ops.go` |
| `instance_backup.lock` | `internal/grpcserver/signed_backup_ops.go` |
| `instance_backup.restore` | `internal/grpcserver/signed_backup_ops.go` |

### `license.*` (2)

| Метод | Файл обработчика |
| --- | --- |
| `license.activate` | `internal/grpcserver/signed_privileged_intent.go` |
| `license.status` | `internal/grpcserver/signed_privileged_intent.go` |

### `logs.*` (2)

| Метод | Файл обработчика |
| --- | --- |
| `logs.clear` | `internal/grpcserver/signed_privileged_intent.go` |
| `logs.tail` | `internal/grpcserver/signed_privileged_intent.go` |

### `matrix.*` (2)

| Метод | Файл обработчика |
| --- | --- |
| `matrix.deploy` | `internal/grpcserver/signed_phase10_websites.go` |
| `matrix.templates` | `internal/grpcserver/signed_runtime_read.go` |

### `nginx.*` (3)

| Метод | Файл обработчика |
| --- | --- |
| `nginx.reload` | `internal/grpcserver/signed_lifecycle_write.go` |
| `nginx.snippet` | `internal/grpcserver/signed_privileged_intent.go` |
| `nginx.snippet.apply` | `internal/grpcserver/signed_privileged_intent.go` |

### `php_cli.*` (2)

| Метод | Файл обработчика |
| --- | --- |
| `php_cli.get` | `internal/grpcserver/signed_phase10_websites.go` |
| `php_cli.set` | `internal/grpcserver/signed_phase10_websites.go` |

### `php_fpm.*` (5)

| Метод | Файл обработчика |
| --- | --- |
| `php_fpm.ini.get` | `internal/grpcserver/signed_phase10_websites.go` |
| `php_fpm.ini.set` | `internal/grpcserver/signed_phase10_websites.go` |
| `php_fpm.pools` | `internal/grpcserver/signed_runtime_read.go` |
| `php_fpm.service` | `internal/grpcserver/signed_privileged_intent.go` |
| `php_fpm.switch` | `internal/grpcserver/signed_lifecycle_write.go` |

### `runtime.*` (2)

| Метод | Файл обработчика |
| --- | --- |
| `runtime.placement.federation.dispatch` | `internal/grpcserver/signed_instance_container.go` |
| `runtime.placement.federation.dispatch_plan` | `internal/grpcserver/signed_instance_container.go` |

### `site_backup.*` (4)

| Метод | Файл обработчика |
| --- | --- |
| `site_backup.create` | `internal/grpcserver/signed_lifecycle_write.go` |
| `site_backup.delete` | `internal/grpcserver/signed_lifecycle_write.go` |
| `site_backup.list` | `internal/grpcserver/signed_runtime_read.go` |
| `site_backup.restore` | `internal/grpcserver/signed_lifecycle_write.go` |

### `ssh.*` (1)

| Метод | Файл обработчика |
| --- | --- |
| `ssh.config` | `internal/grpcserver/signed_privileged_intent.go` |

### `ssl.*` (5)

| Метод | Файл обработчика |
| --- | --- |
| `ssl.cert` | `internal/grpcserver/signed_privileged_intent.go` |
| `ssl.issue` | `internal/grpcserver/signed_lifecycle_write.go` |
| `ssl.list` | `internal/grpcserver/signed_runtime_read.go` |
| `ssl.renew_force` | `internal/grpcserver/signed_lifecycle_write.go` |
| `ssl.settings` | `internal/grpcserver/signed_cloud_write.go` |

### `storage.*` (8)

| Метод | Файл обработчика |
| --- | --- |
| `storage.clean` | `internal/grpcserver/signed_cloud_write.go` |
| `storage.create` | `internal/grpcserver/signed_cloud_write.go` |
| `storage.delete` | `internal/grpcserver/signed_cloud_write.go` |
| `storage.list` | `internal/grpcserver/signed_runtime_read.go` |
| `storage.oauth.init` | `internal/grpcserver/signed_cloud_write.go` |
| `storage.probe` | `internal/grpcserver/signed_cloud_write.go` |
| `storage.ssh.keygen` | `internal/grpcserver/signed_cloud_write.go` |
| `storage.update` | `internal/grpcserver/signed_cloud_write.go` |

### `supervisor.*` (12)

| Метод | Файл обработчика |
| --- | --- |
| `supervisor.create_venv` | `internal/grpcserver/signed_cloud_write.go` |
| `supervisor.delete` | `internal/grpcserver/signed_lifecycle_write.go` |
| `supervisor.env.get` | `internal/grpcserver/signed_runtime_read.go` |
| `supervisor.env.save` | `internal/grpcserver/signed_cloud_write.go` |
| `supervisor.install_deps` | `internal/grpcserver/signed_cloud_write.go` |
| `supervisor.list` | `internal/grpcserver/signed_runtime_read.go` |
| `supervisor.logs.tail` | `internal/grpcserver/signed_cloud_write.go` |
| `supervisor.restart` | `internal/grpcserver/signed_lifecycle_write.go` |
| `supervisor.scan_package` | `internal/grpcserver/signed_cloud_write.go` |
| `supervisor.start` | `internal/grpcserver/signed_lifecycle_write.go` |
| `supervisor.status` | `internal/grpcserver/signed_runtime_read.go` |
| `supervisor.stop` | `internal/grpcserver/signed_lifecycle_write.go` |

### `vfs.*` (5)

| Метод | Файл обработчика |
| --- | --- |
| `vfs.delete` | `internal/grpcserver/signed_cloud_write.go` |
| `vfs.list` | `internal/grpcserver/signed_cloud_write.go` |
| `vfs.mkdir` | `internal/grpcserver/signed_cloud_write.go` |
| `vfs.read` | `internal/grpcserver/signed_cloud_write.go` |
| `vfs.sha256` | `internal/grpcserver/signed_cloud_write.go` |

### `vhost.*` (58)

| Метод | Файл обработчика |
| --- | --- |
| `vhost.adopt` | `internal/grpcserver/signed_lifecycle_write.go` |
| `vhost.aliases.set` | `internal/grpcserver/signed_lifecycle_write.go` |
| `vhost.apply` | `internal/grpcserver/signed_lifecycle_write.go` |
| `vhost.autoindex.get` | `internal/grpcserver/signed_runtime_read.go` |
| `vhost.autoindex.set` | `internal/grpcserver/signed_site_write.go` |
| `vhost.cache.clear` | `internal/grpcserver/signed_cloud_write.go` |
| `vhost.clone` | `internal/grpcserver/signed_lifecycle_write.go` |
| `vhost.config` | `internal/grpcserver/signed_runtime_read.go` |
| `vhost.default_site.get` | `internal/grpcserver/signed_runtime_read.go` |
| `vhost.default_site.set` | `internal/grpcserver/signed_site_write.go` |
| `vhost.delete` | `internal/grpcserver/signed_lifecycle_write.go` |
| `vhost.directories.scan` | `internal/grpcserver/signed_cloud_write.go` |
| `vhost.directories.set` | `internal/grpcserver/signed_lifecycle_write.go` |
| `vhost.error_pages.get` | `internal/grpcserver/signed_runtime_read.go` |
| `vhost.error_pages.set` | `internal/grpcserver/signed_site_write.go` |
| `vhost.execute_deny.delete` | `internal/grpcserver/signed_site_write.go` |
| `vhost.execute_deny.list` | `internal/grpcserver/signed_runtime_read.go` |
| `vhost.execute_deny.save` | `internal/grpcserver/signed_site_write.go` |
| `vhost.fix_permissions` | `internal/grpcserver/signed_phase10_websites.go` |
| `vhost.health` | `internal/grpcserver/signed_runtime_read.go` |
| `vhost.hotlink.get` | `internal/grpcserver/signed_runtime_read.go` |
| `vhost.hotlink.set` | `internal/grpcserver/signed_site_write.go` |
| `vhost.index.get` | `internal/grpcserver/signed_runtime_read.go` |
| `vhost.index.set` | `internal/grpcserver/signed_site_write.go` |
| `vhost.list` | `internal/grpcserver/signed_runtime_read.go` |
| `vhost.logs` | `internal/grpcserver/signed_runtime_read.go` |
| `vhost.maintenance` | `internal/grpcserver/signed_lifecycle_write.go` |
| `vhost.open_basedir.get` | `internal/grpcserver/signed_cloud_write.go` |
| `vhost.open_basedir.set` | `internal/grpcserver/signed_cloud_write.go` |
| `vhost.preset` | `internal/grpcserver/signed_lifecycle_write.go` |
| `vhost.proxy.delete` | `internal/grpcserver/signed_site_write.go` |
| `vhost.proxy.list` | `internal/grpcserver/signed_runtime_read.go` |
| `vhost.proxy.purge_cache` | `internal/grpcserver/signed_site_write.go` |
| `vhost.proxy.save` | `internal/grpcserver/signed_site_write.go` |
| `vhost.punycode.convert` | `internal/grpcserver/signed_runtime_read.go` |
| `vhost.redirects.delete` | `internal/grpcserver/signed_site_write.go` |
| `vhost.redirects.list` | `internal/grpcserver/signed_runtime_read.go` |
| `vhost.redirects.save` | `internal/grpcserver/signed_site_write.go` |
| `vhost.redirects.toggle` | `internal/grpcserver/signed_site_write.go` |
| `vhost.reset_default` | `internal/grpcserver/signed_cloud_write.go` |
| `vhost.revisions` | `internal/grpcserver/signed_privileged_intent.go` |
| `vhost.rewrite.apply_preset` | `internal/grpcserver/signed_cloud_write.go` |
| `vhost.rewrite.get` | `internal/grpcserver/signed_runtime_read.go` |
| `vhost.rewrite.presets` | `internal/grpcserver/signed_runtime_read.go` |
| `vhost.rewrite.save` | `internal/grpcserver/signed_cloud_write.go` |
| `vhost.rollback` | `internal/grpcserver/signed_lifecycle_write.go` |
| `vhost.security.auth.list` | `internal/grpcserver/signed_cloud_write.go` |
| `vhost.security.auth.remove` | `internal/grpcserver/signed_cloud_write.go` |
| `vhost.security.auth.set` | `internal/grpcserver/signed_cloud_write.go` |
| `vhost.size.calculate` | `internal/grpcserver/signed_runtime_read.go` |
| `vhost.ssl_suite.get` | `internal/grpcserver/signed_runtime_read.go` |
| `vhost.ssl_suite.set` | `internal/grpcserver/signed_site_write.go` |
| `vhost.test` | `internal/grpcserver/signed_lifecycle_write.go` |
| `vhost.toggle` | `internal/grpcserver/signed_lifecycle_write.go` |
| `vhost.traffic_limit.get` | `internal/grpcserver/signed_runtime_read.go` |
| `vhost.traffic_limit.set` | `internal/grpcserver/signed_site_write.go` |
| `vhost.welcome.get` | `internal/grpcserver/signed_welcome.go` |
| `vhost.welcome.set` | `internal/grpcserver/signed_welcome.go` |
