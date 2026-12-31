---
id: agent-core-rpc-intents-reference
cluster: novus-os
category: agent-core-agent-core-reference
order: 50
status: active
version: 0.8.1-dev
title: "Довідник gRPC RPC та підписаних намірів"
description: "Повний каталог усіх 5 сервісів gRPC (143 RPC) та всіх підписаних методів ExecuteWebsiteIntent, реалізованих у novus-agent v0.8.1-dev."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/REFERENCE_RPC_AND_INTENTS.md
managed_by: sync_private_docs
---
# Довідник gRPC RPC та підписаних намірів

Цей довідник згенеровано безпосередньо з `proto/*.proto` та `internal/grpcserver/signed_*.go` для версії `v0.8.1-dev`.

## Перевірка працездатності gRPC (`grpc.health.v1.Health`)

Непідписаний виняток для перевірок готовності. Повертає `SERVING` для `""` (порожнє ім'я сервісу), а також для зареєстрованих імен сервісів і застарілих псевдонімів (`novus.agent.v1.*`, `novus.v1.*`, `novus.runtime.v1.*`).

## Зареєстровані сервіси gRPC (`package novus.agent.v1`)

| Сервіс | Файл Proto | RPC у Proto | Реалізовано | Статус |
| --- | --- | ---: | ---: | --- |
| `NovusAgent` | `proto/novus.proto` | 31 | 31 | Повністю реалізовано |
| `InstanceService` | `proto/novus.proto` | 24 | 24 | Повністю реалізовано |
| `BackupService` | `proto/novus.proto` | 4 | 4 | Повністю реалізовано |
| `NovusRuntimeSurface` | `proto/novus_runtime_surface.proto` | 78 | 78 | Повністю реалізовано |
| `NovusFileSystem` | `proto/novus_fs.proto` | 6 | 1 | **Зареєстровано; лише `ReadFileStream`** (5 RPC повертають `Unimplemented`) |

### `NovusAgent` (`proto/novus.proto`)

| RPC | Запит | Відповідь | Статус |
| --- | --- | --- | --- |
| `AgentTelemetry` | `AgentTelemetryRequest` | `AgentTelemetryResponse` | Реалізовано |
| `NetworkDiagnose` | `NetworkDiagnoseRequest` | `NetworkDiagnoseResponse` | Реалізовано |
| `NetworkRemediatePlan` | `NetworkRemediatePlanRequest` | `NetworkRemediatePlanResponse` | Реалізовано |
| `NetworkRemediateApply` | `NetworkRemediateApplyRequest` | `NetworkRemediateApplyResponse` | Реалізовано |
| `NetworkRemediateRollback` | `NetworkRemediateRollbackRequest` | `NetworkRemediateRollbackResponse` | Реалізовано |
| `DockerManager` | `DockerManagerRequest` | `DockerManagerResponse` | Реалізовано |
| `PtyStream` | `stream PtyStreamFrame` | `stream PtyStreamFrame` | Реалізовано |
| `RotateMasterSecret` | `RotateMasterSecretRequest` | `RotateMasterSecretResponse` | Реалізовано |
| `PairNode` | `PairNodeRequest` | `PairNodeResponse` | Реалізовано |
| `UnclaimNode` | `UnclaimNodeRequest` | `UnclaimNodeResponse` | Реалізовано |
| `UpdateAgent` | `UpdateAgentRequest` | `UpdateAgentResponse` | Реалізовано |
| `GetOsLifecycleStatus` | `NodeOsRequest` | `OsLifecycleReport` | Реалізовано |
| `ApplyOsUpdates` | `ApplyUpdatesRequest` | `stream OsTaskLogChunk` | Реалізовано |
| `RunMajorDistroUpgrade` | `MajorUpgradeRequest` | `stream OsTaskLogChunk` | Реалізовано |
| `CreateOsSnapshot` | `CreateSnapshotRequest` | `stream OsTaskLogChunk` | Реалізовано |
| `RestoreOsSnapshot` | `RestoreSnapshotRequest` | `stream OsTaskLogChunk` | Реалізовано |
| `ListOsSnapshots` | `NodeRequest` | `OsSnapshotsList` | Реалізовано |
| `DeleteOsSnapshot` | `DeleteSnapshotRequest` | `OperationStatus` | Реалізовано |
| `GetHostRuntimes` | `NodeRequest` | `HostRuntimesReport` | Реалізовано |
| `GetInstalledPackages` | `PackagesQueryRequest` | `PackagesListResponse` | Реалізовано |
| `GetMaintenanceHealth` | `NodeRequest` | `MaintenanceHealthReport` | Реалізовано |
| `ExecuteMaintenanceAction` | `MaintenanceActionRequest` | `stream OsTaskLogChunk` | Реалізовано |
| `ManageUbuntuPro` | `UbuntuProRequest` | `UbuntuProResponse` | Реалізовано |
| `SetUpdateSchedulePolicy` | `UpdatePolicyRequest` | `OperationStatus` | Реалізовано |
| `GetNetworkUsageReport` | `NodeNetworkUsageRequest` | `NodeNetworkUsageReport` | Реалізовано |
| `InitializeNetworkCycle` | `NodeNetworkUsageRequest` | `NodeNetworkUsageReport` | Реалізовано |
| `ReconfigureNetworkCycle` | `ReconfigureNetworkCycleRequest` | `NodeNetworkUsageReport` | Реалізовано |
| `GetWanTrafficDeltas` | `GetWanTrafficDeltasRequest` | `WanTrafficDeltasResponse` | Реалізовано |
| `ExecuteWebsiteIntent` | `WebsiteIntentRequest` | `WebsiteIntentResponse` | Реалізовано |
| `ReadDatabaseArtifact` | `DatabaseArtifactHeader` | `stream DatabaseArtifactChunk` | Реалізовано |
| `RestoreDatabaseArtifact` | `stream DatabaseArtifactUpload` | `DatabaseArtifactReceipt` | Реалізовано |
### `InstanceService` (`proto/novus.proto`)

| RPC | Запит | Відповідь | Статус |
| --- | --- | --- | --- |
| `CreateInstance` | `CreateInstanceRequest` | `stream CreateInstanceProgress` | Реалізовано |
| `CreateInstalledInstance` | `CreateInstalledInstanceRequest` | `stream CreateInstanceProgress` | Реалізовано |
| `ReinstallInstance` | `ReinstallInstanceRequest` | `stream CreateInstanceProgress` | Реалізовано |
| `PreflightPreservingReinstall` | `PreflightPreservingReinstallRequest` | `PreflightPreservingReinstallResponse` | Реалізовано |
| `GetPreservingReinstallReceipt` | `GetPreservingReinstallReceiptRequest` | `GetPreservingReinstallReceiptResponse` | Реалізовано |
| `AcceptPreservingReinstall` | `AcceptPreservingReinstallRequest` | `GetPreservingReinstallReceiptResponse` | Реалізовано |
| `ExecutePreservingReinstall` | `ExecutePreservingReinstallRequest` | `PreservingReinstallResult` | Реалізовано |
| `GetPreservingReinstallResult` | `GetPreservingReinstallResultRequest` | `PreservingReinstallResult` | Реалізовано |
| `FinalizePreservingReinstall` | `FinalizePreservingReinstallRequest` | `FinalizePreservingReinstallResponse` | Реалізовано |
| `ExportInstanceTransferSource` | `ExportInstanceTransferSourceRequest` | `stream InstanceTransferSourceFrame` | Реалізовано |
| `StageInstanceTransferDestination` | `stream InstanceTransferDestinationFrame` | `InstanceTransferDestinationReceipt` | Реалізовано |
| `GetInstanceTransferDestination` | `ObserveInstanceTransferDestinationRequest` | `InstanceTransferDestinationReceipt` | Реалізовано |
| `PublishInstanceTransferVolume` | `PublishInstanceTransferVolumeRequest` | `InstanceTransferDestinationReceipt` | Реалізовано |
| `GetPublishedInstanceTransferVolume` | `ObservePublishedInstanceTransferVolumeRequest` | `InstanceTransferDestinationReceipt` | Реалізовано |
| `InspectInstanceTransferSource` | `InspectInstanceTransferSourceRequest` | `InstanceTransferProfile` | Реалізовано |
| `PrepareInstanceTransferContainer` | `PrepareInstanceTransferContainerRequest` | `InstanceTransferContainerReceipt` | Реалізовано |
| `GetPreparedInstanceTransferContainer` | `ObservePreparedInstanceTransferContainerRequest` | `InstanceTransferContainerReceipt` | Реалізовано |
| `ActivateInstanceTransferContainer` | `ActivateInstanceTransferContainerRequest` | `InstanceTransferContainerReceipt` | Реалізовано |
| `GetRunningInstanceTransferContainer` | `ObserveRunningInstanceTransferContainerRequest` | `InstanceTransferContainerReceipt` | Реалізовано |
| `CheckInstanceTransferActivation` | `CheckInstanceTransferActivationRequest` | `InstanceTransferContainerReceipt` | Реалізовано |
| `ApplyInstanceTransferReturn` | `ApplyInstanceTransferReturnRequest` | `InstanceTransferDestinationReceipt` | Реалізовано |
| `GetAppliedInstanceTransferReturn` | `ObserveAppliedInstanceTransferReturnRequest` | `InstanceTransferDestinationReceipt` | Реалізовано |
| `CheckPorts` | `CheckPortsRequest` | `CheckPortsResponse` | Реалізовано |
| `AllocatePorts` | `AllocatePortsRequest` | `AllocatePortsResponse` | Реалізовано |
### `BackupService` (`proto/novus.proto`)

| RPC | Запит | Відповідь | Статус |
| --- | --- | --- | --- |
| `CreateBackup` | `CreateBackupRequest` | `stream BackupProgress` | Реалізовано |
| `RestoreBackup` | `RestoreBackupRequest` | `stream BackupProgress` | Реалізовано |
| `DeleteBackup` | `DeleteBackupRequest` | `DeleteBackupResponse` | Реалізовано |
| `ListBackups` | `ListBackupsRequest` | `ListBackupsResponse` | Реалізовано |

### `NovusFileSystem` (`proto/novus_fs.proto`)

| RPC | Запит | Відповідь | Статус |
| --- | --- | --- | --- |
| `ListDirectory` | `ListDirectoryRequest` | `ListDirectoryResponse` | **Нереалізована заглушка** |
| `GetFileInfo` | `GetFileInfoRequest` | `GetFileInfoResponse` | **Нереалізована заглушка** |
| `DeleteFile` | `DeleteFileRequest` | `DeleteFileResponse` | **Нереалізована заглушка** |
| `SetPermissions` | `SetPermissionsRequest` | `SetPermissionsResponse` | **Нереалізована заглушка** |
| `ReadFileStream` | `ReadFileStreamRequest` | `stream ReadFileStreamResponse` | Реалізовано |
| `WriteFileStream` | `stream WriteFileStreamRequest` | `WriteFileStreamResponse` | **Нереалізована заглушка** |

### `NovusRuntimeSurface` (`proto/novus_runtime_surface.proto`)

| RPC | Запит | Відповідь | Статус |
| --- | --- | --- | --- |
| `HostInfo` | `HostInfoRequest` | `HostInfoResponse` | Реалізовано |
| `RuntimeContainers` | `RuntimeContainersRequest` | `RuntimeContainersResponse` | Реалізовано |
| `RuntimeNodeCapabilities` | `RuntimeNodeCapabilitiesRequest` | `RuntimeNodeCapabilitiesResponse` | Реалізовано |
| `RuntimeNodeHealth` | `RuntimeNodeHealthRequest` | `RuntimeNodeHealthResponse` | Реалізовано |
| `RuntimePlacementDryRun` | `RuntimePlacementDryRunRequest` | `RuntimePlacementDryRunResponse` | Реалізовано |
| `RuntimePlacementCommit` | `RuntimePlacementCommitRequest` | `RuntimePlacementCommitResponse` | Реалізовано |
| `RuntimePlacementFederationDispatch` | `RuntimePlacementFederationDispatchRequest` | `RuntimePlacementFederationDispatchResponse` | Реалізовано |
| `RuntimePlacementFederationDispatchPlan` | `RuntimePlacementFederationDispatchPlanRequest` | `RuntimePlacementFederationDispatchPlanResponse` | Реалізовано |
| `RuntimePlacementFederationDispatchDeliver` | `RuntimePlacementFederationDispatchDeliverRequest` | `RuntimePlacementFederationDispatchDeliverResponse` | Реалізовано |
| `RuntimePlacementFederationDispatchAck` | `RuntimePlacementFederationDispatchAckRequest` | `RuntimePlacementFederationDispatchAckResponse` | Реалізовано |
| `RuntimePlacementFederationDispatchInspect` | `RuntimePlacementFederationDispatchInspectRequest` | `RuntimePlacementFederationDispatchInspectResponse` | Реалізовано |
| `RuntimePlacementReservationsList` | `RuntimePlacementReservationsListRequest` | `RuntimePlacementReservationsListResponse` | Реалізовано |
| `RuntimePlacementRelease` | `RuntimePlacementReleaseRequest` | `RuntimePlacementReleaseResponse` | Реалізовано |
| `RuntimeNodeMaintenanceSet` | `RuntimeNodeMaintenanceSetRequest` | `RuntimeNodeMaintenanceSetResponse` | Реалізовано |
| `RuntimeInventory` | `RuntimeInventoryRequest` | `RuntimeInventoryResponse` | Реалізовано |
| `RuntimeNetworkPortIntentsPlan` | `RuntimeNetworkPortIntentsPlanRequest` | `RuntimeNetworkPortIntentsPlanResponse` | Реалізовано |
| `RuntimeNetworkPortIntentsApply` | `RuntimeNetworkPortIntentsApplyRequest` | `RuntimeNetworkPortIntentsApplyResponse` | Реалізовано |
| `RuntimeNetworkTransactionsList` | `RuntimeNetworkTransactionsListRequest` | `RuntimeNetworkTransactionsListResponse` | Реалізовано |
| `RuntimeNetworkTransactionInspect` | `RuntimeNetworkTransactionInspectRequest` | `RuntimeNetworkTransactionInspectResponse` | Реалізовано |
| `RuntimeNetworkBlocklistAdd` | `RuntimeNetworkBlocklistAddRequest` | `RuntimeNetworkPolicyOperationResponse` | Реалізовано |
| `RuntimeNetworkBlocklistRemove` | `RuntimeNetworkBlocklistRemoveRequest` | `RuntimeNetworkPolicyOperationResponse` | Реалізовано |
| `RuntimeNetworkBlocklistList` | `RuntimeNetworkBlocklistListRequest` | `RuntimeNetworkBlocklistListResponse` | Реалізовано |
| `RuntimeVmList` | `RuntimeVmListRequest` | `RuntimeVmListResponse` | Реалізовано |
| `RuntimeVmInspect` | `RuntimeVmInspectRequest` | `RuntimeVmInspectResponse` | Реалізовано |
| `RuntimeVmConsoleMetadata` | `RuntimeVmConsoleMetadataRequest` | `RuntimeVmConsoleMetadataResponse` | Реалізовано |
| `RuntimeVmStart` | `RuntimeVmStartRequest` | `RuntimeVmOperationResponse` | Реалізовано |
| `RuntimeVmStop` | `RuntimeVmStopRequest` | `RuntimeVmOperationResponse` | Реалізовано |
| `RuntimeVmForceStop` | `RuntimeVmForceStopRequest` | `RuntimeVmOperationResponse` | Реалізовано |
| `RuntimeVmReboot` | `RuntimeVmRebootRequest` | `RuntimeVmOperationResponse` | Реалізовано |
| `RuntimeVmResize` | `RuntimeVmResizeRequest` | `RuntimeVmOperationResponse` | Реалізовано |
| `RuntimeVmCreate` | `RuntimeVmCreateRequest` | `RuntimeVmOperationResponse` | Реалізовано |
| `RuntimeVmClone` | `RuntimeVmCloneRequest` | `RuntimeVmOperationResponse` | Реалізовано |
| `RuntimeVmSnapshotCreate` | `RuntimeVmSnapshotCreateRequest` | `RuntimeVmOperationResponse` | Реалізовано |
| `RuntimeVmSnapshotRestore` | `RuntimeVmSnapshotRestoreRequest` | `RuntimeVmOperationResponse` | Реалізовано |
| `RuntimeVmSnapshotList` | `RuntimeVmSnapshotListRequest` | `RuntimeVmSnapshotListResponse` | Реалізовано |
| `RuntimeVmSnapshotDelete` | `RuntimeVmSnapshotDeleteRequest` | `RuntimeVmOperationResponse` | Реалізовано |
| `RuntimeVmDelete` | `RuntimeVmDeleteRequest` | `RuntimeVmOperationResponse` | Реалізовано |
| `RuntimeComposeProjectsList` | `RuntimeComposeProjectsListRequest` | `RuntimeComposeProjectsListResponse` | Реалізовано |
| `RuntimeComposeProjectInspect` | `RuntimeComposeProjectInspectRequest` | `RuntimeComposeProjectInspectResponse` | Реалізовано |
| `RuntimeComposeProjectUp` | `RuntimeComposeProjectUpRequest` | `RuntimeComposeOperationResponse` | Реалізовано |
| `RuntimeComposeProjectDown` | `RuntimeComposeProjectDownRequest` | `RuntimeComposeOperationResponse` | Реалізовано |
| `RuntimeComposeServiceRestart` | `RuntimeComposeServiceRestartRequest` | `RuntimeComposeOperationResponse` | Реалізовано |
| `RuntimeComposeProjectPull` | `RuntimeComposeProjectPullRequest` | `RuntimeComposeOperationResponse` | Реалізовано |
| `RuntimeComposeProjectValidate` | `RuntimeComposeProjectValidateRequest` | `RuntimeComposeProjectValidateResponse` | Реалізовано |
| `RuntimeComposeProjectHealth` | `RuntimeComposeProjectHealthRequest` | `RuntimeComposeProjectHealthResponse` | Реалізовано |
| `RuntimeComposeProjectLogsTail` | `RuntimeComposeProjectLogsTailRequest` | `RuntimeComposeProjectLogsTailResponse` | Реалізовано |
| `RuntimeComposeProjectAdopt` | `RuntimeComposeProjectAdoptRequest` | `RuntimeComposeProjectAdoptResponse` | Реалізовано |
| `VfsList` | `VfsListRequest` | `VfsListResponse` | Реалізовано |
| `VfsStat` | `VfsStatRequest` | `VfsStatResponse` | Реалізовано |
| `VfsRead` | `VfsReadRequest` | `VfsReadResponse` | Реалізовано |
| `VfsWrite` | `VfsWriteRequest` | `VfsOperationResponse` | Реалізовано |
| `VfsDelete` | `VfsDeleteRequest` | `VfsOperationResponse` | Реалізовано |
| `VfsChmod` | `VfsChmodRequest` | `VfsOperationResponse` | Реалізовано |
| `VfsMove` | `VfsMoveRequest` | `VfsOperationResponse` | Реалізовано |
| `VfsCopy` | `VfsCopyRequest` | `VfsOperationResponse` | Реалізовано |
| `VfsMkdir` | `VfsMkdirRequest` | `VfsOperationResponse` | Реалізовано |
| `VfsCompress` | `VfsCompressRequest` | `VfsOperationResponse` | Реалізовано |
| `VfsExtract` | `VfsExtractRequest` | `VfsOperationResponse` | Реалізовано |
| `VfsUploadInit` | `VfsUploadInitRequest` | `VfsUploadInitResponse` | Реалізовано |
| `VfsUploadChunk` | `VfsUploadChunkRequest` | `VfsUploadChunkResponse` | Реалізовано |
| `VfsUploadFinalize` | `VfsUploadFinalizeRequest` | `VfsOperationResponse` | Реалізовано |
| `RuntimeContainerInspect` | `RuntimeContainerInspectRequest` | `RuntimeContainerInspectResponse` | Реалізовано |
| `RuntimeContainerStats` | `RuntimeContainerStatsRequest` | `RuntimeContainerStatsResponse` | Реалізовано |
| `RuntimeContainerCreate` | `RuntimeContainerCreateRequest` | `RuntimeContainerCreateResponse` | Реалізовано |
| `RuntimeContainerRemove` | `RuntimeContainerRemoveRequest` | `RuntimeContainerRemoveResponse` | Реалізовано |
| `RuntimeContainerPower` | `RuntimeContainerPowerRequest` | `RuntimeContainerPowerResponse` | Реалізовано |
| `RuntimeImages` | `RuntimeImagesRequest` | `RuntimeImagesResponse` | Реалізовано |
| `RuntimeImageRemove` | `RuntimeImageRemoveRequest` | `RuntimeImageRemoveResponse` | Реалізовано |
| `RuntimeImagePrune` | `RuntimeImagePruneRequest` | `RuntimeImagePruneResponse` | Реалізовано |
| `ContainerFsList` | `ContainerFsListRequest` | `ContainerFsListResponse` | Реалізовано |
| `ContainerFsRead` | `ContainerFsReadRequest` | `ContainerFsReadResponse` | Реалізовано |
| `ContainerFsWrite` | `ContainerFsWriteRequest` | `VfsOperationResponse` | Реалізовано |
| `ContainerFsMkdir` | `ContainerFsMkdirRequest` | `VfsOperationResponse` | Реалізовано |
| `ContainerFsDelete` | `ContainerFsDeleteRequest` | `VfsOperationResponse` | Реалізовано |
| `ContainerFsRename` | `ContainerFsRenameRequest` | `VfsOperationResponse` | Реалізовано |
| `ContainerFsPull` | `ContainerFsPullRequest` | `stream ContainerFsPullProgress` | Реалізовано |
| `WebsiteSslCertificates` | `WebsiteSslCertificatesRequest` | `WebsiteSslCertificatesResponse` | Реалізовано |
| `WebsiteSslCertificate` | `WebsiteSslCertificateRequest` | `WebsiteSslCertificateResponse` | Реалізовано |

## Каталог підписаних методів `ExecuteWebsiteIntent`

Усього унікальних рядків методів намірів, виявлених у `internal/grpcserver/signed_*.go` та `website_intent.go`: **167**.

> **Межа безпеки:** усі методи вимагають автентифікованого gRPC із підписом HMAC (`x-panel-uuid`, `x-request-timestamp`, `x-signature`). `database.artifact.read` та `database.artifact.restore_copy` додатково вимагають перевіреного клієнтського сертифіката TLS (mTLS). `matrix.deploy` **дозволено** в підписаному gRPC (`ipc_policy.go`) і заборонено лише в непідписаному Unix IPC.

### `backup.*` (7)

| Метод | Файл обробника |
| --- | --- |
| `backup.db.delete` | `internal/grpcserver/signed_backup_ops.go` |
| `backup.dispatch` | `internal/grpcserver/signed_cloud_write.go` |
| `backup.download` | `internal/grpcserver/signed_backup_ops.go` |
| `backup.purge` | `internal/grpcserver/signed_backup_ops.go` |
| `backup.restore_drill` | `internal/grpcserver/signed_cloud_write.go` |
| `backup.restore_webroot_copy` | `internal/grpcserver/signed_cloud_write.go` |
| `backup.snapshot` | `internal/grpcserver/signed_backup_ops.go` |

### `cloudflare.*` (5)

| Метод | Файл обробника |
| --- | --- |
| `cloudflare.delete_record` | `internal/grpcserver/signed_phase10_websites.go` |
| `cloudflare.get_records` | `internal/grpcserver/signed_cloud_write.go` |
| `cloudflare.toggle_proxy` | `internal/grpcserver/signed_cloud_write.go` |
| `cloudflare.upsert_record` | `internal/grpcserver/signed_phase10_websites.go` |
| `cloudflare.verify` | `internal/grpcserver/signed_cloud_write.go` |

### `cron.*` (3)

| Метод | Файл обробника |
| --- | --- |
| `cron.job.add` | `internal/grpcserver/signed_host_write.go` |
| `cron.job.update` | `internal/grpcserver/signed_host_write.go` |
| `cron.list` | `internal/grpcserver/signed_privileged_intent.go` |

### `database.*` (18)

| Метод | Файл обробника |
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

| Метод | Файл обробника |
| --- | --- |
| `fail2ban.jail` | `internal/grpcserver/signed_privileged_intent.go` |
| `fail2ban.jails` | `internal/grpcserver/signed_privileged_intent.go` |
| `fail2ban.unban` | `internal/grpcserver/signed_host_write.go` |

### `firewall.*` (5)

| Метод | Файл обробника |
| --- | --- |
| `firewall.disable` | `internal/grpcserver/signed_host_write.go` |
| `firewall.enable` | `internal/grpcserver/signed_host_write.go` |
| `firewall.rule.add` | `internal/grpcserver/signed_host_write.go` |
| `firewall.rule.delete` | `internal/grpcserver/signed_host_write.go` |
| `firewall.status` | `internal/grpcserver/signed_privileged_intent.go` |

### `host.*` (3)

| Метод | Файл обробника |
| --- | --- |
| `host.docker.install` | `internal/grpcserver/signed_instance_container.go` |
| `host.docker.status` | `internal/grpcserver/signed_instance_container.go` |
| `host.storage.cleanup` | `internal/grpcserver/signed_instance_container.go` |

### `instance.*` (7)

| Метод | Файл обробника |
| --- | --- |
| `instance.container.logs` | `internal/grpcserver/signed_instance_container.go` |
| `instance.container.logs_rotate` | `internal/grpcserver/signed_instance_container.go` |
| `instance.container.state` | `internal/grpcserver/signed_instance_container.go` |
| `instance.files.pull` | `internal/grpcserver/signed_instance_container.go` |
| `instance.gateways.fix_permissions` | `internal/grpcserver/signed_instance_container.go` |
| `instance.image.rebuild` | `internal/grpcserver/signed_instance_container.go` |
| `instance.volume.unbound` | `internal/grpcserver/signed_instance_container.go` |

### `instance_backup.*` (5)

| Метод | Файл обробника |
| --- | --- |
| `instance_backup.create` | `internal/grpcserver/signed_backup_ops.go` |
| `instance_backup.delete` | `internal/grpcserver/signed_backup_ops.go` |
| `instance_backup.list` | `internal/grpcserver/signed_backup_ops.go` |
| `instance_backup.lock` | `internal/grpcserver/signed_backup_ops.go` |
| `instance_backup.restore` | `internal/grpcserver/signed_backup_ops.go` |

### `license.*` (2)

| Метод | Файл обробника |
| --- | --- |
| `license.activate` | `internal/grpcserver/signed_privileged_intent.go` |
| `license.status` | `internal/grpcserver/signed_privileged_intent.go` |

### `logs.*` (2)

| Метод | Файл обробника |
| --- | --- |
| `logs.clear` | `internal/grpcserver/signed_privileged_intent.go` |
| `logs.tail` | `internal/grpcserver/signed_privileged_intent.go` |

### `matrix.*` (2)

| Метод | Файл обробника |
| --- | --- |
| `matrix.deploy` | `internal/grpcserver/signed_phase10_websites.go` |
| `matrix.templates` | `internal/grpcserver/signed_runtime_read.go` |

### `nginx.*` (3)

| Метод | Файл обробника |
| --- | --- |
| `nginx.reload` | `internal/grpcserver/signed_lifecycle_write.go` |
| `nginx.snippet` | `internal/grpcserver/signed_privileged_intent.go` |
| `nginx.snippet.apply` | `internal/grpcserver/signed_privileged_intent.go` |

### `php_cli.*` (2)

| Метод | Файл обробника |
| --- | --- |
| `php_cli.get` | `internal/grpcserver/signed_phase10_websites.go` |
| `php_cli.set` | `internal/grpcserver/signed_phase10_websites.go` |

### `php_fpm.*` (5)

| Метод | Файл обробника |
| --- | --- |
| `php_fpm.ini.get` | `internal/grpcserver/signed_phase10_websites.go` |
| `php_fpm.ini.set` | `internal/grpcserver/signed_phase10_websites.go` |
| `php_fpm.pools` | `internal/grpcserver/signed_runtime_read.go` |
| `php_fpm.service` | `internal/grpcserver/signed_privileged_intent.go` |
| `php_fpm.switch` | `internal/grpcserver/signed_lifecycle_write.go` |

### `runtime.*` (2)

| Метод | Файл обробника |
| --- | --- |
| `runtime.placement.federation.dispatch` | `internal/grpcserver/signed_instance_container.go` |
| `runtime.placement.federation.dispatch_plan` | `internal/grpcserver/signed_instance_container.go` |

### `site_backup.*` (4)

| Метод | Файл обробника |
| --- | --- |
| `site_backup.create` | `internal/grpcserver/signed_lifecycle_write.go` |
| `site_backup.delete` | `internal/grpcserver/signed_lifecycle_write.go` |
| `site_backup.list` | `internal/grpcserver/signed_runtime_read.go` |
| `site_backup.restore` | `internal/grpcserver/signed_lifecycle_write.go` |

### `ssh.*` (1)

| Метод | Файл обробника |
| --- | --- |
| `ssh.config` | `internal/grpcserver/signed_privileged_intent.go` |

### `ssl.*` (5)

| Метод | Файл обробника |
| --- | --- |
| `ssl.cert` | `internal/grpcserver/signed_privileged_intent.go` |
| `ssl.issue` | `internal/grpcserver/signed_lifecycle_write.go` |
| `ssl.list` | `internal/grpcserver/signed_runtime_read.go` |
| `ssl.renew_force` | `internal/grpcserver/signed_lifecycle_write.go` |
| `ssl.settings` | `internal/grpcserver/signed_cloud_write.go` |

### `storage.*` (8)

| Метод | Файл обробника |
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

| Метод | Файл обробника |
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

| Метод | Файл обробника |
| --- | --- |
| `vfs.delete` | `internal/grpcserver/signed_cloud_write.go` |
| `vfs.list` | `internal/grpcserver/signed_cloud_write.go` |
| `vfs.mkdir` | `internal/grpcserver/signed_cloud_write.go` |
| `vfs.read` | `internal/grpcserver/signed_cloud_write.go` |
| `vfs.sha256` | `internal/grpcserver/signed_cloud_write.go` |

### `vhost.*` (58)

| Метод | Файл обробника |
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
