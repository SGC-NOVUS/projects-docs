---
id: agent-core-configuration
cluster: novus-os
category: agent-core-agent-core-reference
order: 40
status: active
version: 0.8.1-dev
title: Справочник конфигурации Agent-Core
description: Полный справочник переменных окружения для novus-agent v0.8.1-dev, включая
  слушатели, TLS/mTLS, безопасность, VFS, флаги функций, квоты ВМ, cloudvfs, ACME
  и устаревшие псевдонимы.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/CONFIGURATION.md
managed_by: sync_private_docs
---
# Справочник конфигурации Agent-Core

Все настройки демона читаются исключительно из переменных окружения (`internal/config/config.go` и считыватели подсистем). Файл конфигурации YAML/JSON для настроек демона **отсутствует**.

> **Важное примечание о `NOVUS_AGENT_RESOURCE_PROFILE`:** бинарный файл Go `novus-agent` **не** читает `NOVUS_AGENT_RESOURCE_PROFILE`. Эта переменная интерпретируется drop-in-обёрткой systemd (`/etc/systemd/system/novus-agent.service.d/20-resource-profile.conf`), создаваемой `novus-installer`.

## 1. Слушатели, TLS/mTLS и IPC

| Переменная | По умолчанию | Назначение |
| --- | --- | --- |
| `NOVUS_AGENT_GRPC_LISTEN` | `:9443` | Адрес слушателя gRPC с TLS 1.3 |
| `NOVUS_AGENT_HTTP_LISTEN` | `127.0.0.1:8080` | Локальный loopback-слушатель совместимости для HTTP/WS/проб (не публикуйте наружу) |
| `NOVUS_AGENT_UNIX_SOCKET` | `/run/novus/agent.sock` | Сокет совместимости Unix IPC (только `agent.ping`, `ping`, `status`) |
| `NOVUS_AGENT_IPC_GROUP` | `novus-panel` | Группа-владелец сокета (`0660`; каталог `0750`). `www-data` отклоняется; при отсутствии группы выполняется откат на `0600` |
| `NOVUS_AGENT_SSH_LISTEN` | `:2022` | Слушатель совместимости SSH только для SFTP |
| `NOVUS_AGENT_SSH_HOST_KEY_FILE` | `<dirname(state)>/ssh_host_rsa_key` | Постоянный ключ хоста RSA-2048 (`0600`) |
| `NOVUS_AGENT_TLS_CERT` | `/etc/novus/tls/agent.crt` | Сертификат сервера gRPC |
| `NOVUS_AGENT_TLS_KEY` | `/etc/novus/tls/agent.key` | Закрытый ключ сервера gRPC |
| `NOVUS_AGENT_GRPC_CLIENT_CA` | *(не задано)* | Пакет доверия PEM, включающий обязательный **mTLS** (`RequireAndVerifyClientCert`, TLS 1.3), в том числе для RPC проверки работоспособности и сопряжения |
| `NOVUS_AGENT_TLS_AUTOGEN_DIR` | `/etc/novus/tls` | Каталог автоматически создаваемых и ротируемых самоподписанных сертификатов ECDSA P-256 (используется только если `NOVUS_AGENT_GRPC_CLIENT_CA` не задан) |
| `NOVUS_AGENT_WS_ALLOWED_ORIGINS` | вычисляется из `NOVUS_AGENT_PANEL_URL` + `http://127.0.0.1,http://localhost` | Список разрешённых значений `Origin` для WebSocket через запятую (также динамически синхронизируется через метаданные gRPC `x-novus-ws-allowed-origins`) |

## 2. Выделенный слушатель HTTPS-загрузки VFS (по принципу «всё или ничего»)

Отключён, пока не заданы **все четыре** основные настройки:

| Переменная | По умолчанию | Назначение |
| --- | --- | --- |
| `NOVUS_AGENT_UPLOAD_HTTPS_URL` | *(не задано)* | Публичный URL `https://`, оканчивающийся на `/api/v1/vfs/stream-upload` |
| `NOVUS_AGENT_UPLOAD_HTTP_LISTEN` | *(не задано)* | Явный адрес привязки `host:port` |
| `NOVUS_AGENT_UPLOAD_TLS_CERT` | *(не задано)* | Сертификат TLS (не должен быть доступен для записи группе или остальным пользователям) |
| `NOVUS_AGENT_UPLOAD_TLS_KEY` | *(не задано)* | Закрытый ключ TLS (должен иметь права `0600` — без битов для группы и остальных) |
| `NOVUS_AGENT_UPLOAD_ALLOWED_ORIGINS` | *(пусто)* | Точный список разрешённых значений `Origin` панели |

## 3. Состояние, сопряжение, безопасность и лицензирование

| Переменная | По умолчанию | Назначение |
| --- | --- | --- |
| `NOVUS_AGENT_STATE_FILE` | `/etc/novus/agent.yaml` | Зашифрованный AES-256-GCM файл состояния сопряжения (устаревший псевдоним: `NOVUS_AGENT_STATE_PATH`) |
| `NOVUS_AGENT_STATE_ENCRYPTION_KEY` | *(пусто)* | Ключ шифрования для `agent.yaml` (обязателен в промышленной эксплуатации) |
| `NOVUS_AGENT_PAIRING_TOKEN_TTL_MINUTES` | `15` | TTL токена сопряжения (значения `< 1` сбрасываются к `15`) |
| `NOVUS_AGENT_ALLOWED_CLOCK_SKEW_SECONDS` | `15` | Максимальное расхождение часов для запросов с подписью HMAC |
| `NOVUS_AGENT_RATE_LIMIT_PER_MINUTE` | `600` | Ограничение частоты запросов на одну панель |
| `NOVUS_AGENT_RATE_LIMIT_BURST` | `120` | Ёмкость всплесков алгоритма token-bucket |
| `NOVUS_AGENT_AUDIT_LOG_ENABLED` | `true` | Структурированное журналирование аудита безопасности в формате JSON-lines в stderr |
| `NOVUS_AGENT_INGRESS_SIGNING_SECRET` | *(не задано)* | Отдельный секрет для подписи входящих SFTP-запросов (резервный переход к `NOVUS_AGENT_SHARED_SECRET` / `AGENT_SHARED_SECRET`) |
| `NOVUS_AGENT_SHARED_SECRET` | *(не задано)* | Общий мастер-секрет для совместимости (устаревший псевдоним: `AGENT_SHARED_SECRET`) |
| `NOVUS_LICENSE_ENFORCEMENT` | `off` | `off` (не задано) отключает проверки коммерческой лицензии; `on` или любое другое непустое значение включает проверку лицензии Ed25519 |
| `NOVUS_AGENT_LICENSE_FILE` | `/etc/novus/secrets/novus-license.token` | Путь к файлу токена лицензии Ed25519 |

## 4. VFS, среда выполнения, Docker, резервные копии и телеметрия

| Переменная | По умолчанию | Назначение |
| --- | --- | --- |
| `NOVUS_AGENT_DOCKER_SOCKET` | `/var/run/docker.sock` | Путь к сокету Docker Engine |
| `NOVUS_AGENT_VFS_POLICY_MODE` | `scoped_runtime` | `scoped_runtime` (только корневые каталоги томов) или `host_admin` (`/` — только явно, выводит предупреждение) |
| `NOVUS_AGENT_VFS_SCOPED_ROOTS` | `/var/lib/novus/volumes/games,/var/lib/novus/volumes/service,/var/lib/novus/volumes/web` | Разрешённые корневые каталоги в режиме `scoped_runtime` (устаревший псевдоним: `NOVUS_AGENT_VFS_ALLOWED_ROOTS`) |
| `NOVUS_AGENT_VFS_UPLOAD_DIR` | `/var/lib/novus/uploads` | Промежуточный каталог для возобновляемых загрузок |
| `NOVUS_AGENT_VFS_WORK_DIR` | `/var/lib/novus/work` | Рабочий каталог для временных операций с архивами и файлами |
| `NOVUS_AGENT_VFS_EXTRACT_MAX_ARCHIVE_BYTES` | `536870912` (512 MiB) | Максимальный размер сжатого архива |
| `NOVUS_AGENT_VFS_EXTRACT_MAX_ENTRIES` | `10000` | Максимальное количество записей в архиве |
| `NOVUS_AGENT_VFS_EXTRACT_MAX_ENTRY_BYTES` | `1073741824` (1 GiB) | Максимальный размер одного распакованного файла |
| `NOVUS_AGENT_VFS_EXTRACT_MAX_OUTPUT_BYTES` | `4294967296` (4 GiB) | Максимальный суммарный размер распакованных данных |
| `NOVUS_AGENT_VFS_UPLOAD_MAX_BYTES` | `10737418240` (10 GiB) | Максимальный размер сеанса загрузки VFS |
| `NOVUS_AGENT_VFS_UPLOAD_MAX_CHUNK_BYTES` | `4194304` (4 MiB) | Максимальный размер одного фрагмента загрузки |
| `NOVUS_AGENT_SSL_CERT_DIR` | `/etc/novus/certs` | Каталог управляемых сертификатов SSL |
| `NOVUS_AGENT_BACKUP_DIR` | `/var/lib/novus/backups` | Локальная рабочая область резервных копий |
| `NOVUS_AGENT_TELEMETRY_DISK_MOUNT` | `/` | Точка монтирования для снятия телеметрии диска |
| `OTEL_SDK_DISABLED` | `true` (по умолчанию внутри обёртки Docker) | Управляет OpenTelemetry SDK внутри контейнеров |

## 5. Управление оболочкой PTY

| Переменная | По умолчанию | Назначение |
| --- | --- | --- |
| `NOVUS_AGENT_PTY_SHELL` | `/bin/bash` | Интерактивная оболочка по умолчанию |
| `NOVUS_AGENT_PTY_CWD` | `/` | Рабочий каталог по умолчанию |
| `NOVUS_AGENT_PTY_ALLOWED_SHELLS` | 10 путей (`/bin` и `/usr/bin` для `bash`, `sh`, `zsh`, `dash`, `ash`) | Разрешённые исполняемые файлы PTY |

## 6. Флаги функций перевстановления и межузлового переноса экземпляров

| Переменная | По умолчанию | Назначение |
| --- | --- | --- |
| `NOVUS_AGENT_REINSTALL_EXECUTION_ENABLED` | **`true`** | Включает выполнение переустановки с сохранением данных (`Preserving Reinstall`) |
| `NOVUS_AGENT_INSTANCE_TRANSFER_EXPORT_ENABLED` | **`false`** | Этап экспортного потока на исходном узле |
| `NOVUS_AGENT_INSTANCE_TRANSFER_STAGE_ENABLED` | **`false`** | Промежуточное размещение на целевом узле |
| `NOVUS_AGENT_INSTANCE_TRANSFER_PUBLISH_ENABLED` | **`false`** | Публикация перенесённого тома |
| `NOVUS_AGENT_INSTANCE_TRANSFER_CONTAINER_ENABLED` | **`false`** | Подготовка и активация перенесённого контейнера |
| `NOVUS_AGENT_INSTANCE_TRANSFER_RETURN_STAGE_ENABLED` | **`false`** | Промежуточное размещение при обратном переносе |
| `NOVUS_AGENT_INSTANCE_TRANSFER_RETURN_APPLY_ENABLED` | **`false`** | Применение обратного переноса |
| `NOVUS_AGENT_INSTANCE_TRANSFER_BRIDGE_ENABLED` | **`false`** | Мостовой транспорт переноса |
| `NOVUS_AGENT_INSTANCE_TRANSFER_LOOPBACK_TCP_ENABLED` | **`false`** | Режим переноса через loopback TCP |

## 7. Квоты ВМ, видимость консоли и размещение (`runtime_surface`)

| Переменная | По умолчанию | Назначение |
| --- | --- | --- |
| `NOVUS_VM_TEMPLATE_MAX_VCPU` | по политике | Максимум vCPU на шаблонную ВМ |
| `NOVUS_VM_TEMPLATE_MAX_MEMORY_MIB` | по политике | Максимум ОЗУ (MiB) на шаблонную ВМ |
| `NOVUS_VM_TEMPLATE_MAX_DISK_MIB` | по политике | Максимум диска (MiB) на шаблонную ВМ |
| `NOVUS_VM_TEMPLATE_MAX_VMS` | по политике | Максимум шаблонных ВМ на узле |
| `NOVUS_VM_SNAPSHOT_MAX_PER_VM` | по политике | Максимум снимков на одну ВМ |
| `NOVUS_VM_TEMPLATE_QUOTA_POLICY_PATH` | `/etc/novus/runtime-vm-quota-policy.json` | Переопределение пути к JSON-файлу политики квот ВМ |
| `NOVUS_VM_CONSOLE_PREFERRED_ENDPOINT_KIND` | по политике | Предпочитаемый тип конечной точки консоли ВМ |
| `NOVUS_VM_CONSOLE_EXPOSE_GRAPHICS_ENDPOINTS` | по политике | Публиковать ли конечные точки графической консоли |
| `NOVUS_VM_CONSOLE_ENDPOINT_VISIBILITY_PROFILE` | по политике | Фильтр видимости для метаданных консоли |
| `NOVUS_PLACEMENT_DISK_PATH` | `/` | Путь к диску, оцениваемый для размещения в федерации |
| `NOVUS_NODE_TAGS` | *(пусто)* | Теги размещения через запятую, анонсируемые узлом |

## 8. Исходящий обработчик панели, облачный OAuth, ACME и systemd

| Переменная | По умолчанию | Назначение |
| --- | --- | --- |
| `NOVUS_AGENT_PANEL_URL` | *(пусто)* | Базовый URL панели для `panel_command_worker` и резервного значения Origin для WS |
| `NOVUS_AGENT_PANEL_TOKEN` | *(пусто)* | Необязательный bearer-токен панели для `panel_command_worker` |
| `NOVUS_ID_ISSUER` | *(пусто)* | URL издателя OIDC, используемый в потоках OAuth `pkg/cloudvfs` |
| `NOVUS_ID_OAUTH_CLIENT_ID` | *(пусто)* | Идентификатор клиента OAuth, используемый в `pkg/cloudvfs` |
| `NOVUS_CLOUDFLARE_API_TOKEN` | *(пусто)* | API-токен Cloudflare DNS для `pkg/acme` (резервные: `CLOUDFLARE_API_TOKEN`, `CF_API_TOKEN`) |
| `NOTIFY_SOCKET` | *(systemd)* | Путь к Unix-сокету, используемый `sd_notify` (`READY=1`, `WATCHDOG=1`) |
| `WATCHDOG_USEC` | *(systemd)* | Интервал watchdog в микросекундах; демон отправляет пинг каждые `WATCHDOG_USEC / 2` (по умолчанию 30 с) |
| `PORT` | *(не задано)* | Общий резервный порт среды выполнения, проверяемый в отдельных вспомогательных путях |

## 9. Диагностические переменные `novus-grpc-probe`

Используются как значения по умолчанию, если флаги CLI не указаны для `novus-grpc-probe`:

- `NOVUS_AGENT_GRPC_ENDPOINT` (`-endpoint`, по умолчанию `127.0.0.1:9443`)
- `NOVUS_PANEL_UUID` (`-panel-uuid`)
- `AGENT_SHARED_SECRET` (`-master-secret`)
- `NOVUS_LOCAL_AGENT_ID` (`-node-uuid`, по умолчанию `local`)

## 10. Файлы политик и состояния среды выполнения

| Путь | Назначение |
| --- | --- |
| `/etc/novus/agent.yaml` | Зашифрованное AES-256-GCM состояние сопряжения (`agent_uuid`, `panel_uuid`, мастер-секрет, токены сопряжения) |
| `/etc/novus/os_lifecycle_policy.json` | Политика обновлений и обслуживания ОС |
| `/etc/novus/runtime-vm-quota-policy.json` | Политика квот ВМ и профиля консоли |
| `/etc/novus/vm-templates` | Каталог шаблонов ВМ |
| `/etc/novus/secrets/novus-license.token` | Токен лицензии Ed25519 (при включённой проверке лицензий) |
| `<dirname(state)>/reinstall-receipts` | Долговечные квитанции переустановки с сохранением данных |
| `/var/backups/novus/cloud_mounts/local_vault/NOVUS_BACKUPS` | Локальное зеркало хранилища cloud-VFS |

## 11. Устаревшие псевдонимы переменных окружения

| Устаревший псевдоним | Канонический ключ | Поведение |
| --- | --- | --- |
| `NOVUS_AGENT_STATE_PATH` | `NOVUS_AGENT_STATE_FILE` | При установке обеих переменных приоритет у канонического ключа; выводится предупреждение об устаревании |
| `NOVUS_AGENT_VFS_ALLOWED_ROOTS` | `NOVUS_AGENT_VFS_SCOPED_ROOTS` | Приоритет у канонического ключа; подразумевает `scoped_runtime`, если `NOVUS_AGENT_VFS_POLICY_MODE` не задан |
| `AGENT_SHARED_SECRET` | `NOVUS_AGENT_SHARED_SECRET` | Резервный псевдоним для совместимости |
