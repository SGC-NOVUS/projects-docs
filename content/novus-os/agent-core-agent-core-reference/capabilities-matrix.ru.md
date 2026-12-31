---
id: agent-core-capabilities-matrix
cluster: novus-os
category: agent-core-agent-core-reference
order: 55
status: active
version: 0.8.1-dev
title: Матрица возможностей агента и флагов по умолчанию
description: Наглядный перечень активных, отключённых по умолчанию, доступных только
  в режиме предпросмотра и нереализованных возможностей в novus-agent v0.8.1-dev.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/CAPABILITIES_MATRIX.md
managed_by: sync_private_docs
---
# Матрица возможностей агента и флагов по умолчанию

В этой таблице зафиксирован точный статус подсистем `novus-agent` (`v0.8.1-dev`) из коробки, чтобы операторы и интеграторы понимали, что работает сразу, что требует явного включения, а что пока является заглушкой.

| Интерфейс / функция | Статус по умолчанию | Управляющий флаг / источник | Примечания |
| --- | --- | --- | --- |
| `NovusAgent` (31 RPC) | **Включено** | `proto/novus.proto` | Телеметрия, обновления и снимки ОС, Ubuntu Pro, биллинг WAN, Docker, PTY, сопряжение, `UpdateAgent`, `ExecuteWebsiteIntent`, артефакты БД |
| Ядро `InstanceService` и порты | **Включено** | `proto/novus.proto` | Создание, установка, переустановка, `CheckPorts`, `AllocatePorts` |
| Переустановка с сохранением данных (`Preserving Reinstall`) | **Включено (`true`)** | `NOVUS_AGENT_REINSTALL_EXECUTION_ENABLED` | Долговечные квитанции в `<dirname(state)>/reinstall-receipts` |
| Межузловой перенос экземпляров (8 этапов) | **Отключено (`false`)** | `NOVUS_AGENT_INSTANCE_TRANSFER_{EXPORT,STAGE,PUBLISH,CONTAINER,RETURN_STAGE,RETURN_APPLY,BRIDGE,LOOPBACK_TCP}_ENABLED` | Включайте только нужные этапы согласованно на исходном и целевом узлах |
| `BackupService` (4 RPC) | **Включено** | `proto/novus.proto` | Оркестрация резервного копирования |
| `NovusRuntimeSurface` (78 RPC) | **Включено** | `proto/novus_runtime_surface.proto` | Инвентаризация, Compose, CRUD/снимки ВМ, федерация, VFS, ContainerFS, метаданные SSL, контейнеры и образы |
| `NovusFileSystem.ReadFileStream` | **Включено** | `proto/novus_fs.proto` | Только потоковое чтение |
| `NovusFileSystem` (остальные 5 RPC) | **Нереализованная заглушка** | `file_system_service.go` | `ListDirectory`, `GetFileInfo`, `DeleteFile`, `SetPermissions`, `WriteFileStream` возвращают `Unimplemented` |
| `NetworkRemediatePlan/Apply/Rollback` | **Только предпросмотр** | `NETWORK_GUEST_REMEDIATION_RUNBOOK.md` | Следуйте регламенту режима предпросмотра перед изменением гостевой сети |
| Интент `matrix.deploy` | **Включено (только подписанный gRPC)** | `ipc_policy.go` | Разрешено через `ExecuteWebsiteIntent`; запрещено через неподписанный Unix IPC |
| `NOVUS_AGENT_VFS_POLICY_MODE` | **`scoped_runtime`** | `config.go` | Ограничено `/var/lib/novus/volumes/{games,service,web}`; режим `host_admin` требует явного включения |
| Выделенная HTTPS-загрузка VFS | **Отключено** | Все 4 переменные `NOVUS_AGENT_UPLOAD_*` | Необходимо задать URL, адрес прослушивания, сертификат и ключ одновременно |
| Проверка лицензий | **Отключено (`off`)** | `NOVUS_LICENSE_ENFORCEMENT` | Задайте `on` для принудительной проверки токенов лицензии Ed25519 |
| Слушатель SSH (`:2022`) | **Только SFTP** | `internal/sshserver/server.go` | Интерактивная оболочка и обработчики `exec` не обслуживаются |
| `panel_command_worker` | **Условно** | `NOVUS_AGENT_PANEL_URL` + токен/секрет | Забирает команды планировщика, долговечного резервного копирования и проб мониторинга |
| Самообновление `UpdateAgent` | **Только Linux `amd64`/`arm64`** | `internal/modules/update_manager/` | Проверяет SHA-256, сохраняет `.bak` для отката, перезапускает юнит systemd |
