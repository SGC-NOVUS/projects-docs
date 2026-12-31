---
id: agent-core-rpc-intents-reference
cluster: novus-os
category: agent-core-agent-core-reference
order: 50
status: active
version: 0.8.1-dev
title: gRPC RPC & Signed Intent Reference
description: Complete catalog of all 5 gRPC services (143 RPCs) and all signed ExecuteWebsiteIntent
  methods implemented in novus-agent v0.8.1-dev.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/REFERENCE_RPC_AND_INTENTS.md
managed_by: sync_private_docs
---
# gRPC RPC & Signed Intent Reference

This reference is generated directly from `proto/*.proto` and `internal/grpcserver/signed_*.go` at `v0.8.1-dev`.

## gRPC Health Check (`grpc.health.v1.Health`)

Unsigned exception for readiness probes. Reports `SERVING` for `""` (empty service name) plus registered service and legacy alias names (`novus.agent.v1.*`, `novus.v1.*`, `novus.runtime.v1.*`).

## Registered gRPC Services (`package novus.agent.v1`)

| Service | Proto File | Proto RPCs | Implemented | Status |
| --- | --- | ---: | ---: | --- |
| `NovusAgent` | `proto/novus.proto` | 31 | 31 | Fully implemented |
| `InstanceService` | `proto/novus.proto` | 24 | 24 | Fully implemented |
| `BackupService` | `proto/novus.proto` | 4 | 4 | Fully implemented |
| `NovusRuntimeSurface` | `proto/novus_runtime_surface.proto` | 78 | 78 | Fully implemented |
| `NovusFileSystem` | `proto/novus_fs.proto` | 6 | 1 | **Registered; `ReadFileStream` only** (5 RPCs return `Unimplemented`) |

### `NovusAgent` (`proto/novus.proto`)

| RPC | Request | Response | Status |
| --- | --- | --- | --- |
| `AgentTelemetry` | `AgentTelemetryRequest` | `AgentTelemetryResponse` | Implemented |
| `NetworkDiagnose` | `NetworkDiagnoseRequest` | `NetworkDiagnoseResponse` | Implemented |
| `NetworkRemediatePlan` | `NetworkRemediatePlanRequest` | `NetworkRemediatePlanResponse` | Implemented |
| `NetworkRemediateApply` | `NetworkRemediateApplyRequest` | `NetworkRemediateApplyResponse` | Implemented |
| `NetworkRemediateRollback` | `NetworkRemediateRollbackRequest` | `NetworkRemediateRollbackResponse` | Implemented |
| `DockerManager` | `DockerManagerRequest` | `DockerManagerResponse` | Implemented |
| `PtyStream` | `stream PtyStreamFrame` | `stream PtyStreamFrame` | Implemented |
| `RotateMasterSecret` | `RotateMasterSecretRequest` | `RotateMasterSecretResponse` | Implemented |
| `PairNode` | `PairNodeRequest` | `PairNodeResponse` | Implemented |
| `UnclaimNode` | `UnclaimNodeRequest` | `UnclaimNodeResponse` | Implemented |
| `UpdateAgent` | `UpdateAgentRequest` | `UpdateAgentResponse` | Implemented |
| `GetOsLifecycleStatus` | `NodeOsRequest` | `OsLifecycleReport` | Implemented |
| `ApplyOsUpdates` | `ApplyUpdatesRequest` | `stream OsTaskLogChunk` | Implemented |
| `RunMajorDistroUpgrade` | `MajorUpgradeRequest` | `stream OsTaskLogChunk` | Implemented |
| `CreateOsSnapshot` | `CreateSnapshotRequest` | `stream OsTaskLogChunk` | Implemented |
| `RestoreOsSnapshot` | `RestoreSnapshotRequest` | `stream OsTaskLogChunk` | Implemented |
| `ListOsSnapshots` | `NodeRequest` | `OsSnapshotsList` | Implemented |
| `DeleteOsSnapshot` | `DeleteSnapshotRequest` | `OperationStatus` | Implemented |
| `GetHostRuntimes` | `NodeRequest` | `HostRuntimesReport` | Implemented |
| `GetInstalledPackages` | `PackagesQueryRequest` | `PackagesListResponse` | Implemented |
| `GetMaintenanceHealth` | `NodeRequest` | `MaintenanceHealthReport` | Implemented |
| `ExecuteMaintenanceAction` | `MaintenanceActionRequest` | `stream OsTaskLogChunk` | Implemented |
| `ManageUbuntuPro` | `UbuntuProRequest` | `UbuntuProResponse` | Implemented |
| `SetUpdateSchedulePolicy` | `UpdatePolicyRequest` | `OperationStatus` | Implemented |
| `GetNetworkUsageReport` | `NodeNetworkUsageRequest` | `NodeNetworkUsageReport` | Implemented |
| `InitializeNetworkCycle` | `NodeNetworkUsageRequest` | `NodeNetworkUsageReport` | Implemented |
| `ReconfigureNetworkCycle` | `ReconfigureNetworkCycleRequest` | `NodeNetworkUsageReport` | Implemented |
| `GetWanTrafficDeltas` | `GetWanTrafficDeltasRequest` | `WanTrafficDeltasResponse` | Implemented |
| `ExecuteWebsiteIntent` | `WebsiteIntentRequest` | `WebsiteIntentResponse` | Implemented |
| `ReadDatabaseArtifact` | `DatabaseArtifactHeader` | `stream DatabaseArtifactChunk` | Implemented |
| `RestoreDatabaseArtifact` | `stream DatabaseArtifactUpload` | `DatabaseArtifactReceipt` | Implemented |
### `InstanceService` (`proto/novus.proto`)

| RPC | Request | Response | Status |
| --- | --- | --- | --- |
| `CreateInstance` | `CreateInstanceRequest` | `stream CreateInstanceProgress` | Implemented |
| `CreateInstalledInstance` | `CreateInstalledInstanceRequest` | `stream CreateInstanceProgress` | Implemented |
| `ReinstallInstance` | `ReinstallInstanceRequest` | `stream CreateInstanceProgress` | Implemented |
| `PreflightPreservingReinstall` | `PreflightPreservingReinstallRequest` | `PreflightPreservingReinstallResponse` | Implemented |
| `GetPreservingReinstallReceipt` | `GetPreservingReinstallReceiptRequest` | `GetPreservingReinstallReceiptResponse` | Implemented |
| `AcceptPreservingReinstall` | `AcceptPreservingReinstallRequest` | `GetPreservingReinstallReceiptResponse` | Implemented |
| `ExecutePreservingReinstall` | `ExecutePreservingReinstallRequest` | `PreservingReinstallResult` | Implemented |
| `GetPreservingReinstallResult` | `GetPreservingReinstallResultRequest` | `PreservingReinstallResult` | Implemented |
| `FinalizePreservingReinstall` | `FinalizePreservingReinstallRequest` | `FinalizePreservingReinstallResponse` | Implemented |
| `ExportInstanceTransferSource` | `ExportInstanceTransferSourceRequest` | `stream InstanceTransferSourceFrame` | Implemented |
| `StageInstanceTransferDestination` | `stream InstanceTransferDestinationFrame` | `InstanceTransferDestinationReceipt` | Implemented |
| `GetInstanceTransferDestination` | `ObserveInstanceTransferDestinationRequest` | `InstanceTransferDestinationReceipt` | Implemented |
| `PublishInstanceTransferVolume` | `PublishInstanceTransferVolumeRequest` | `InstanceTransferDestinationReceipt` | Implemented |
| `GetPublishedInstanceTransferVolume` | `ObservePublishedInstanceTransferVolumeRequest` | `InstanceTransferDestinationReceipt` | Implemented |
| `InspectInstanceTransferSource` | `InspectInstanceTransferSourceRequest` | `InstanceTransferProfile` | Implemented |
| `PrepareInstanceTransferContainer` | `PrepareInstanceTransferContainerRequest` | `InstanceTransferContainerReceipt` | Implemented |
| `GetPreparedInstanceTransferContainer` | `ObservePreparedInstanceTransferContainerRequest` | `InstanceTransferContainerReceipt` | Implemented |
| `ActivateInstanceTransferContainer` | `ActivateInstanceTransferContainerRequest` | `InstanceTransferContainerReceipt` | Implemented |
| `GetRunningInstanceTransferContainer` | `ObserveRunningInstanceTransferContainerRequest` | `InstanceTransferContainerReceipt` | Implemented |
| `CheckInstanceTransferActivation` | `CheckInstanceTransferActivationRequest` | `InstanceTransferContainerReceipt` | Implemented |
| `ApplyInstanceTransferReturn` | `ApplyInstanceTransferReturnRequest` | `InstanceTransferDestinationReceipt` | Implemented |
| `GetAppliedInstanceTransferReturn` | `ObserveAppliedInstanceTransferReturnRequest` | `InstanceTransferDestinationReceipt` | Implemented |
| `CheckPorts` | `CheckPortsRequest` | `CheckPortsResponse` | Implemented |
| `AllocatePorts` | `AllocatePortsRequest` | `AllocatePortsResponse` | Implemented |
### `BackupService` (`proto/novus.proto`)

| RPC | Request | Response | Status |
| --- | --- | --- | --- |
| `CreateBackup` | `CreateBackupRequest` | `stream BackupProgress` | Implemented |
| `RestoreBackup` | `RestoreBackupRequest` | `stream BackupProgress` | Implemented |
| `DeleteBackup` | `DeleteBackupRequest` | `DeleteBackupResponse` | Implemented |
| `ListBackups` | `ListBackupsRequest` | `ListBackupsResponse` | Implemented |

### `NovusFileSystem` (`proto/novus_fs.proto`)

| RPC | Request | Response | Status |
| --- | --- | --- | --- |
| `ListDirectory` | `ListDirectoryRequest` | `ListDirectoryResponse` | **Unimplemented stub** |
| `GetFileInfo` | `GetFileInfoRequest` | `GetFileInfoResponse` | **Unimplemented stub** |
| `DeleteFile` | `DeleteFileRequest` | `DeleteFileResponse` | **Unimplemented stub** |
| `SetPermissions` | `SetPermissionsRequest` | `SetPermissionsResponse` | **Unimplemented stub** |
| `ReadFileStream` | `ReadFileStreamRequest` | `stream ReadFileStreamResponse` | Implemented |
| `WriteFileStream` | `stream WriteFileStreamRequest` | `WriteFileStreamResponse` | **Unimplemented stub** |

### `NovusRuntimeSurface` (`proto/novus_runtime_surface.proto`)

| RPC | Request | Response | Status |
| --- | --- | --- | --- |
| `HostInfo` | `HostInfoRequest` | `HostInfoResponse` | Implemented |
| `RuntimeContainers` | `RuntimeContainersRequest` | `RuntimeContainersResponse` | Implemented |
| `RuntimeNodeCapabilities` | `RuntimeNodeCapabilitiesRequest` | `RuntimeNodeCapabilitiesResponse` | Implemented |
| `RuntimeNodeHealth` | `RuntimeNodeHealthRequest` | `RuntimeNodeHealthResponse` | Implemented |
| `RuntimePlacementDryRun` | `RuntimePlacementDryRunRequest` | `RuntimePlacementDryRunResponse` | Implemented |
| `RuntimePlacementCommit` | `RuntimePlacementCommitRequest` | `RuntimePlacementCommitResponse` | Implemented |
| `RuntimePlacementFederationDispatch` | `RuntimePlacementFederationDispatchRequest` | `RuntimePlacementFederationDispatchResponse` | Implemented |
| `RuntimePlacementFederationDispatchPlan` | `RuntimePlacementFederationDispatchPlanRequest` | `RuntimePlacementFederationDispatchPlanResponse` | Implemented |
| `RuntimePlacementFederationDispatchDeliver` | `RuntimePlacementFederationDispatchDeliverRequest` | `RuntimePlacementFederationDispatchDeliverResponse` | Implemented |
| `RuntimePlacementFederationDispatchAck` | `RuntimePlacementFederationDispatchAckRequest` | `RuntimePlacementFederationDispatchAckResponse` | Implemented |
| `RuntimePlacementFederationDispatchInspect` | `RuntimePlacementFederationDispatchInspectRequest` | `RuntimePlacementFederationDispatchInspectResponse` | Implemented |
| `RuntimePlacementReservationsList` | `RuntimePlacementReservationsListRequest` | `RuntimePlacementReservationsListResponse` | Implemented |
| `RuntimePlacementRelease` | `RuntimePlacementReleaseRequest` | `RuntimePlacementReleaseResponse` | Implemented |
| `RuntimeNodeMaintenanceSet` | `RuntimeNodeMaintenanceSetRequest` | `RuntimeNodeMaintenanceSetResponse` | Implemented |
| `RuntimeInventory` | `RuntimeInventoryRequest` | `RuntimeInventoryResponse` | Implemented |
| `RuntimeNetworkPortIntentsPlan` | `RuntimeNetworkPortIntentsPlanRequest` | `RuntimeNetworkPortIntentsPlanResponse` | Implemented |
| `RuntimeNetworkPortIntentsApply` | `RuntimeNetworkPortIntentsApplyRequest` | `RuntimeNetworkPortIntentsApplyResponse` | Implemented |
| `RuntimeNetworkTransactionsList` | `RuntimeNetworkTransactionsListRequest` | `RuntimeNetworkTransactionsListResponse` | Implemented |
| `RuntimeNetworkTransactionInspect` | `RuntimeNetworkTransactionInspectRequest` | `RuntimeNetworkTransactionInspectResponse` | Implemented |
| `RuntimeNetworkBlocklistAdd` | `RuntimeNetworkBlocklistAddRequest` | `RuntimeNetworkPolicyOperationResponse` | Implemented |
| `RuntimeNetworkBlocklistRemove` | `RuntimeNetworkBlocklistRemoveRequest` | `RuntimeNetworkPolicyOperationResponse` | Implemented |
| `RuntimeNetworkBlocklistList` | `RuntimeNetworkBlocklistListRequest` | `RuntimeNetworkBlocklistListResponse` | Implemented |
| `RuntimeVmList` | `RuntimeVmListRequest` | `RuntimeVmListResponse` | Implemented |
| `RuntimeVmInspect` | `RuntimeVmInspectRequest` | `RuntimeVmInspectResponse` | Implemented |
| `RuntimeVmConsoleMetadata` | `RuntimeVmConsoleMetadataRequest` | `RuntimeVmConsoleMetadataResponse` | Implemented |
| `RuntimeVmStart` | `RuntimeVmStartRequest` | `RuntimeVmOperationResponse` | Implemented |
| `RuntimeVmStop` | `RuntimeVmStopRequest` | `RuntimeVmOperationResponse` | Implemented |
| `RuntimeVmForceStop` | `RuntimeVmForceStopRequest` | `RuntimeVmOperationResponse` | Implemented |
| `RuntimeVmReboot` | `RuntimeVmRebootRequest` | `RuntimeVmOperationResponse` | Implemented |
| `RuntimeVmResize` | `RuntimeVmResizeRequest` | `RuntimeVmOperationResponse` | Implemented |
| `RuntimeVmCreate` | `RuntimeVmCreateRequest` | `RuntimeVmOperationResponse` | Implemented |
| `RuntimeVmClone` | `RuntimeVmCloneRequest` | `RuntimeVmOperationResponse` | Implemented |
| `RuntimeVmSnapshotCreate` | `RuntimeVmSnapshotCreateRequest` | `RuntimeVmOperationResponse` | Implemented |
| `RuntimeVmSnapshotRestore` | `RuntimeVmSnapshotRestoreRequest` | `RuntimeVmOperationResponse` | Implemented |
| `RuntimeVmSnapshotList` | `RuntimeVmSnapshotListRequest` | `RuntimeVmSnapshotListResponse` | Implemented |
| `RuntimeVmSnapshotDelete` | `RuntimeVmSnapshotDeleteRequest` | `RuntimeVmOperationResponse` | Implemented |
| `RuntimeVmDelete` | `RuntimeVmDeleteRequest` | `RuntimeVmOperationResponse` | Implemented |
| `RuntimeComposeProjectsList` | `RuntimeComposeProjectsListRequest` | `RuntimeComposeProjectsListResponse` | Implemented |
| `RuntimeComposeProjectInspect` | `RuntimeComposeProjectInspectRequest` | `RuntimeComposeProjectInspectResponse` | Implemented |
| `RuntimeComposeProjectUp` | `RuntimeComposeProjectUpRequest` | `RuntimeComposeOperationResponse` | Implemented |
| `RuntimeComposeProjectDown` | `RuntimeComposeProjectDownRequest` | `RuntimeComposeOperationResponse` | Implemented |
| `RuntimeComposeServiceRestart` | `RuntimeComposeServiceRestartRequest` | `RuntimeComposeOperationResponse` | Implemented |
| `RuntimeComposeProjectPull` | `RuntimeComposeProjectPullRequest` | `RuntimeComposeOperationResponse` | Implemented |
| `RuntimeComposeProjectValidate` | `RuntimeComposeProjectValidateRequest` | `RuntimeComposeProjectValidateResponse` | Implemented |
| `RuntimeComposeProjectHealth` | `RuntimeComposeProjectHealthRequest` | `RuntimeComposeProjectHealthResponse` | Implemented |
| `RuntimeComposeProjectLogsTail` | `RuntimeComposeProjectLogsTailRequest` | `RuntimeComposeProjectLogsTailResponse` | Implemented |
| `RuntimeComposeProjectAdopt` | `RuntimeComposeProjectAdoptRequest` | `RuntimeComposeProjectAdoptResponse` | Implemented |
| `VfsList` | `VfsListRequest` | `VfsListResponse` | Implemented |
| `VfsStat` | `VfsStatRequest` | `VfsStatResponse` | Implemented |
| `VfsRead` | `VfsReadRequest` | `VfsReadResponse` | Implemented |
| `VfsWrite` | `VfsWriteRequest` | `VfsOperationResponse` | Implemented |
| `VfsDelete` | `VfsDeleteRequest` | `VfsOperationResponse` | Implemented |
| `VfsChmod` | `VfsChmodRequest` | `VfsOperationResponse` | Implemented |
| `VfsMove` | `VfsMoveRequest` | `VfsOperationResponse` | Implemented |
| `VfsCopy` | `VfsCopyRequest` | `VfsOperationResponse` | Implemented |
| `VfsMkdir` | `VfsMkdirRequest` | `VfsOperationResponse` | Implemented |
| `VfsCompress` | `VfsCompressRequest` | `VfsOperationResponse` | Implemented |
| `VfsExtract` | `VfsExtractRequest` | `VfsOperationResponse` | Implemented |
| `VfsUploadInit` | `VfsUploadInitRequest` | `VfsUploadInitResponse` | Implemented |
| `VfsUploadChunk` | `VfsUploadChunkRequest` | `VfsUploadChunkResponse` | Implemented |
| `VfsUploadFinalize` | `VfsUploadFinalizeRequest` | `VfsOperationResponse` | Implemented |
| `RuntimeContainerInspect` | `RuntimeContainerInspectRequest` | `RuntimeContainerInspectResponse` | Implemented |
| `RuntimeContainerStats` | `RuntimeContainerStatsRequest` | `RuntimeContainerStatsResponse` | Implemented |
| `RuntimeContainerCreate` | `RuntimeContainerCreateRequest` | `RuntimeContainerCreateResponse` | Implemented |
| `RuntimeContainerRemove` | `RuntimeContainerRemoveRequest` | `RuntimeContainerRemoveResponse` | Implemented |
| `RuntimeContainerPower` | `RuntimeContainerPowerRequest` | `RuntimeContainerPowerResponse` | Implemented |
| `RuntimeImages` | `RuntimeImagesRequest` | `RuntimeImagesResponse` | Implemented |
| `RuntimeImageRemove` | `RuntimeImageRemoveRequest` | `RuntimeImageRemoveResponse` | Implemented |
| `RuntimeImagePrune` | `RuntimeImagePruneRequest` | `RuntimeImagePruneResponse` | Implemented |
| `ContainerFsList` | `ContainerFsListRequest` | `ContainerFsListResponse` | Implemented |
| `ContainerFsRead` | `ContainerFsReadRequest` | `ContainerFsReadResponse` | Implemented |
| `ContainerFsWrite` | `ContainerFsWriteRequest` | `VfsOperationResponse` | Implemented |
| `ContainerFsMkdir` | `ContainerFsMkdirRequest` | `VfsOperationResponse` | Implemented |
| `ContainerFsDelete` | `ContainerFsDeleteRequest` | `VfsOperationResponse` | Implemented |
| `ContainerFsRename` | `ContainerFsRenameRequest` | `VfsOperationResponse` | Implemented |
| `ContainerFsPull` | `ContainerFsPullRequest` | `stream ContainerFsPullProgress` | Implemented |
| `WebsiteSslCertificates` | `WebsiteSslCertificatesRequest` | `WebsiteSslCertificatesResponse` | Implemented |
| `WebsiteSslCertificate` | `WebsiteSslCertificateRequest` | `WebsiteSslCertificateResponse` | Implemented |

## Signed `ExecuteWebsiteIntent` Method Catalog

Total distinct intent method strings detected across `internal/grpcserver/signed_*.go` and `website_intent.go`: **167**.

> **Security boundary:** All methods require authenticated, HMAC-signed gRPC (`x-panel-uuid`, `x-request-timestamp`, `x-signature`). `database.artifact.read` and `database.artifact.restore_copy` additionally require a verified client TLS peer (mTLS). `matrix.deploy` is **allowed** on signed gRPC (`ipc_policy.go`) and denied only on unsigned Unix IPC.

### `backup.*` (7)

| Method | Handler File |
| --- | --- |
| `backup.db.delete` | `internal/grpcserver/signed_backup_ops.go` |
| `backup.dispatch` | `internal/grpcserver/signed_cloud_write.go` |
| `backup.download` | `internal/grpcserver/signed_backup_ops.go` |
| `backup.purge` | `internal/grpcserver/signed_backup_ops.go` |
| `backup.restore_drill` | `internal/grpcserver/signed_cloud_write.go` |
| `backup.restore_webroot_copy` | `internal/grpcserver/signed_cloud_write.go` |
| `backup.snapshot` | `internal/grpcserver/signed_backup_ops.go` |

### `cloudflare.*` (5)

| Method | Handler File |
| --- | --- |
| `cloudflare.delete_record` | `internal/grpcserver/signed_phase10_websites.go` |
| `cloudflare.get_records` | `internal/grpcserver/signed_cloud_write.go` |
| `cloudflare.toggle_proxy` | `internal/grpcserver/signed_cloud_write.go` |
| `cloudflare.upsert_record` | `internal/grpcserver/signed_phase10_websites.go` |
| `cloudflare.verify` | `internal/grpcserver/signed_cloud_write.go` |

### `cron.*` (3)

| Method | Handler File |
| --- | --- |
| `cron.job.add` | `internal/grpcserver/signed_host_write.go` |
| `cron.job.update` | `internal/grpcserver/signed_host_write.go` |
| `cron.list` | `internal/grpcserver/signed_privileged_intent.go` |

### `database.*` (18)

| Method | Handler File |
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

| Method | Handler File |
| --- | --- |
| `fail2ban.jail` | `internal/grpcserver/signed_privileged_intent.go` |
| `fail2ban.jails` | `internal/grpcserver/signed_privileged_intent.go` |
| `fail2ban.unban` | `internal/grpcserver/signed_host_write.go` |

### `firewall.*` (5)

| Method | Handler File |
| --- | --- |
| `firewall.disable` | `internal/grpcserver/signed_host_write.go` |
| `firewall.enable` | `internal/grpcserver/signed_host_write.go` |
| `firewall.rule.add` | `internal/grpcserver/signed_host_write.go` |
| `firewall.rule.delete` | `internal/grpcserver/signed_host_write.go` |
| `firewall.status` | `internal/grpcserver/signed_privileged_intent.go` |

### `host.*` (3)

| Method | Handler File |
| --- | --- |
| `host.docker.install` | `internal/grpcserver/signed_instance_container.go` |
| `host.docker.status` | `internal/grpcserver/signed_instance_container.go` |
| `host.storage.cleanup` | `internal/grpcserver/signed_instance_container.go` |

### `instance.*` (7)

| Method | Handler File |
| --- | --- |
| `instance.container.logs` | `internal/grpcserver/signed_instance_container.go` |
| `instance.container.logs_rotate` | `internal/grpcserver/signed_instance_container.go` |
| `instance.container.state` | `internal/grpcserver/signed_instance_container.go` |
| `instance.files.pull` | `internal/grpcserver/signed_instance_container.go` |
| `instance.gateways.fix_permissions` | `internal/grpcserver/signed_instance_container.go` |
| `instance.image.rebuild` | `internal/grpcserver/signed_instance_container.go` |
| `instance.volume.unbound` | `internal/grpcserver/signed_instance_container.go` |

### `instance_backup.*` (5)

| Method | Handler File |
| --- | --- |
| `instance_backup.create` | `internal/grpcserver/signed_backup_ops.go` |
| `instance_backup.delete` | `internal/grpcserver/signed_backup_ops.go` |
| `instance_backup.list` | `internal/grpcserver/signed_backup_ops.go` |
| `instance_backup.lock` | `internal/grpcserver/signed_backup_ops.go` |
| `instance_backup.restore` | `internal/grpcserver/signed_backup_ops.go` |

### `license.*` (2)

| Method | Handler File |
| --- | --- |
| `license.activate` | `internal/grpcserver/signed_privileged_intent.go` |
| `license.status` | `internal/grpcserver/signed_privileged_intent.go` |

### `logs.*` (2)

| Method | Handler File |
| --- | --- |
| `logs.clear` | `internal/grpcserver/signed_privileged_intent.go` |
| `logs.tail` | `internal/grpcserver/signed_privileged_intent.go` |

### `matrix.*` (2)

| Method | Handler File |
| --- | --- |
| `matrix.deploy` | `internal/grpcserver/signed_phase10_websites.go` |
| `matrix.templates` | `internal/grpcserver/signed_runtime_read.go` |

### `nginx.*` (3)

| Method | Handler File |
| --- | --- |
| `nginx.reload` | `internal/grpcserver/signed_lifecycle_write.go` |
| `nginx.snippet` | `internal/grpcserver/signed_privileged_intent.go` |
| `nginx.snippet.apply` | `internal/grpcserver/signed_privileged_intent.go` |

### `php_cli.*` (2)

| Method | Handler File |
| --- | --- |
| `php_cli.get` | `internal/grpcserver/signed_phase10_websites.go` |
| `php_cli.set` | `internal/grpcserver/signed_phase10_websites.go` |

### `php_fpm.*` (5)

| Method | Handler File |
| --- | --- |
| `php_fpm.ini.get` | `internal/grpcserver/signed_phase10_websites.go` |
| `php_fpm.ini.set` | `internal/grpcserver/signed_phase10_websites.go` |
| `php_fpm.pools` | `internal/grpcserver/signed_runtime_read.go` |
| `php_fpm.service` | `internal/grpcserver/signed_privileged_intent.go` |
| `php_fpm.switch` | `internal/grpcserver/signed_lifecycle_write.go` |

### `runtime.*` (2)

| Method | Handler File |
| --- | --- |
| `runtime.placement.federation.dispatch` | `internal/grpcserver/signed_instance_container.go` |
| `runtime.placement.federation.dispatch_plan` | `internal/grpcserver/signed_instance_container.go` |

### `site_backup.*` (4)

| Method | Handler File |
| --- | --- |
| `site_backup.create` | `internal/grpcserver/signed_lifecycle_write.go` |
| `site_backup.delete` | `internal/grpcserver/signed_lifecycle_write.go` |
| `site_backup.list` | `internal/grpcserver/signed_runtime_read.go` |
| `site_backup.restore` | `internal/grpcserver/signed_lifecycle_write.go` |

### `ssh.*` (1)

| Method | Handler File |
| --- | --- |
| `ssh.config` | `internal/grpcserver/signed_privileged_intent.go` |

### `ssl.*` (5)

| Method | Handler File |
| --- | --- |
| `ssl.cert` | `internal/grpcserver/signed_privileged_intent.go` |
| `ssl.issue` | `internal/grpcserver/signed_lifecycle_write.go` |
| `ssl.list` | `internal/grpcserver/signed_runtime_read.go` |
| `ssl.renew_force` | `internal/grpcserver/signed_lifecycle_write.go` |
| `ssl.settings` | `internal/grpcserver/signed_cloud_write.go` |

### `storage.*` (8)

| Method | Handler File |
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

| Method | Handler File |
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

| Method | Handler File |
| --- | --- |
| `vfs.delete` | `internal/grpcserver/signed_cloud_write.go` |
| `vfs.list` | `internal/grpcserver/signed_cloud_write.go` |
| `vfs.mkdir` | `internal/grpcserver/signed_cloud_write.go` |
| `vfs.read` | `internal/grpcserver/signed_cloud_write.go` |
| `vfs.sha256` | `internal/grpcserver/signed_cloud_write.go` |

### `vhost.*` (58)

| Method | Handler File |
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
