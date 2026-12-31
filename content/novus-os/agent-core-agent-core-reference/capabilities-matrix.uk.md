---
id: agent-core-capabilities-matrix
cluster: novus-os
category: agent-core-agent-core-reference
order: 55
status: active
version: 0.8.1-dev
title: Матриця можливостей агента та прапорців за замовчуванням
description: Чіткий перелік активних, вимкнених за замовчуванням, доступних лише
  в режимі попереднього перегляду та нереалізованих можливостей у novus-agent v0.8.1-dev.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/CAPABILITIES_MATRIX.md
managed_by: sync_private_docs
---
# Матриця можливостей агента та прапорців за замовчуванням

У цій таблиці зафіксовано точний стан підсистем `novus-agent` (`v0.8.1-dev`) «з коробки», щоб оператори та інтегратори розуміли, що працює одразу, що потребує явного ввімкнення, а що наразі є заглушкою.

| Інтерфейс / функція | Стан за замовчуванням | Керівний прапорець / джерело | Примітки |
| --- | --- | --- | --- |
| `NovusAgent` (31 RPC) | **Увімкнено** | `proto/novus.proto` | Телеметрія, оновлення та знімки ОС, Ubuntu Pro, білінг WAN, Docker, PTY, сполучення, `UpdateAgent`, `ExecuteWebsiteIntent`, артефакти БД |
| Ядро `InstanceService` та порти | **Увімкнено** | `proto/novus.proto` | Створення, встановлення, перевстановлення, `CheckPorts`, `AllocatePorts` |
| Перевстановлення зі збереженням даних (`Preserving Reinstall`) | **Увімкнено (`true`)** | `NOVUS_AGENT_REINSTALL_EXECUTION_ENABLED` | Довговічні квитанції в `<dirname(state)>/reinstall-receipts` |
| Міжвузлове перенесення екземплярів (8 етапів) | **Вимкнено (`false`)** | `NOVUS_AGENT_INSTANCE_TRANSFER_{EXPORT,STAGE,PUBLISH,CONTAINER,RETURN_STAGE,RETURN_APPLY,BRIDGE,LOOPBACK_TCP}_ENABLED` | Вмикайте лише потрібні етапи узгоджено на вихідному та цільовому вузлах |
| `BackupService` (4 RPC) | **Увімкнено** | `proto/novus.proto` | Оркестрація резервного копіювання |
| `NovusRuntimeSurface` (78 RPC) | **Увімкнено** | `proto/novus_runtime_surface.proto` | Інвентаризація, Compose, CRUD/знімки ВМ, федерація, VFS, ContainerFS, метадані SSL, контейнери та образи |
| `NovusFileSystem.ReadFileStream` | **Увімкнено** | `proto/novus_fs.proto` | Лише потокове читання |
| `NovusFileSystem` (інші 5 RPC) | **Нереалізована заглушка** | `file_system_service.go` | `ListDirectory`, `GetFileInfo`, `DeleteFile`, `SetPermissions`, `WriteFileStream` повертають `Unimplemented` |
| `NetworkRemediatePlan/Apply/Rollback` | **Лише попередній перегляд** | `NETWORK_GUEST_REMEDIATION_RUNBOOK.md` | Дотримуйтесь посібника режиму попереднього перегляду перед зміною гостьової мережі |
| Інтент `matrix.deploy` | **Увімкнено (лише підписаний gRPC)** | `ipc_policy.go` | Дозволено через `ExecuteWebsiteIntent`; заборонено через непідписаний Unix IPC |
| `NOVUS_AGENT_VFS_POLICY_MODE` | **`scoped_runtime`** | `config.go` | Обмежено `/var/lib/novus/volumes/{games,service,web}`; режим `host_admin` потребує явного ввімкнення |
| Виділене HTTPS-завантаження VFS | **Вимкнено** | Усі 4 змінні `NOVUS_AGENT_UPLOAD_*` | Необхідно задати URL, адресу прослуховування, сертифікат і ключ одночасно |
| Перевірка ліцензій | **Вимкнено (`off`)** | `NOVUS_LICENSE_ENFORCEMENT` | Задайте `on` для примусової перевірки токенів ліцензії Ed25519 |
| Слухач SSH (`:2022`) | **Лише SFTP** | `internal/sshserver/server.go` | Інтерактивна оболонка та обробники `exec` не обслуговуються |
| `panel_command_worker` | **Умовно** | `NOVUS_AGENT_PANEL_URL` + токен/секрет | Забирає команди планувальника, довговічного резервного копіювання та проб моніторингу |
| Самооновлення `UpdateAgent` | **Лише Linux `amd64`/`arm64`** | `internal/modules/update_manager/` | Перевіряє SHA-256, зберігає `.bak` для відкату, перезапускає юніт systemd |
