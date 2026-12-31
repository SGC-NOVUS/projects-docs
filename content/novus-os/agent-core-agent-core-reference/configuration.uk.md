---
id: agent-core-configuration
cluster: novus-os
category: agent-core-agent-core-reference
order: 40
status: active
version: 0.8.1-dev
title: Довідник конфігурації Agent-Core
description: Повний довідник змінних середовища для novus-agent v0.8.1-dev, включно
  зі слухачами, TLS/mTLS, безпекою, VFS, прапорцями функцій, квотами ВМ, cloudvfs,
  ACME та застарілими псевдонімами.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/CONFIGURATION.md
managed_by: sync_private_docs
---
# Довідник конфігурації Agent-Core

Усі налаштування демона зчитуються виключно зі змінних середовища (`internal/config/config.go` та зчитувачі підсистем). Конфігураційний файл YAML/JSON для налаштувань демона **відсутній**.

> **Важлива примітка щодо `NOVUS_AGENT_RESOURCE_PROFILE`:** бінарний файл Go `novus-agent` **не** читає `NOVUS_AGENT_RESOURCE_PROFILE`. Ця змінна інтерпретується drop-in-обгорткою systemd (`/etc/systemd/system/novus-agent.service.d/20-resource-profile.conf`), яку створює `novus-installer`.

## 1. Слухачі, TLS/mTLS та IPC

| Змінна | За замовчуванням | Призначення |
| --- | --- | --- |
| `NOVUS_AGENT_GRPC_LISTEN` | `:9443` | Адреса слухача gRPC із TLS 1.3 |
| `NOVUS_AGENT_HTTP_LISTEN` | `127.0.0.1:8080` | Локальний loopback-слухач сумісності для HTTP/WS/проб (не публікуйте назовні) |
| `NOVUS_AGENT_UNIX_SOCKET` | `/run/novus/agent.sock` | Сокет сумісності Unix IPC (лише `agent.ping`, `ping`, `status`) |
| `NOVUS_AGENT_IPC_GROUP` | `novus-panel` | Група-власник сокета (`0660`; каталог `0750`). `www-data` відхиляється; за відсутності групи виконується відкат до `0600` |
| `NOVUS_AGENT_SSH_LISTEN` | `:2022` | Слухач сумісності SSH лише для SFTP |
| `NOVUS_AGENT_SSH_HOST_KEY_FILE` | `<dirname(state)>/ssh_host_rsa_key` | Постійний ключ хоста RSA-2048 (`0600`) |
| `NOVUS_AGENT_TLS_CERT` | `/etc/novus/tls/agent.crt` | Сертифікат сервера gRPC |
| `NOVUS_AGENT_TLS_KEY` | `/etc/novus/tls/agent.key` | Закритий ключ сервера gRPC |
| `NOVUS_AGENT_GRPC_CLIENT_CA` | *(не задано)* | Пакет довіри PEM, що вмикає обов’язковий **mTLS** (`RequireAndVerifyClientCert`, TLS 1.3), зокрема для RPC перевірки працездатності та сполучення |
| `NOVUS_AGENT_TLS_AUTOGEN_DIR` | `/etc/novus/tls` | Каталог автоматично створюваних і ротованих самопідписаних сертифікатів ECDSA P-256 (використовується лише якщо `NOVUS_AGENT_GRPC_CLIENT_CA` не задано) |
| `NOVUS_AGENT_WS_ALLOWED_ORIGINS` | визначається з `NOVUS_AGENT_PANEL_URL` + `http://127.0.0.1,http://localhost` | Список дозволених значень `Origin` для WebSocket через кому (також динамічно синхронізується через метадані gRPC `x-novus-ws-allowed-origins`) |

## 2. Виділений слухач HTTPS-завантаження VFS (за принципом «усе або нічого»)

Вимкнено, доки не задано **всі чотири** основні налаштування:

| Змінна | За замовчуванням | Призначення |
| --- | --- | --- |
| `NOVUS_AGENT_UPLOAD_HTTPS_URL` | *(не задано)* | Публічний URL `https://`, що закінчується на `/api/v1/vfs/stream-upload` |
| `NOVUS_AGENT_UPLOAD_HTTP_LISTEN` | *(не задано)* | Явна адреса прив’язки `host:port` |
| `NOVUS_AGENT_UPLOAD_TLS_CERT` | *(не задано)* | Сертифікат TLS (не повинен бути доступний для запису групі чи іншим користувачам) |
| `NOVUS_AGENT_UPLOAD_TLS_KEY` | *(не задано)* | Закритий ключ TLS (повинен мати права `0600` — без бітів для групи та інших) |
| `NOVUS_AGENT_UPLOAD_ALLOWED_ORIGINS` | *(порожньо)* | Точний список дозволених значень `Origin` панелі |

## 3. Стан, сполучення, безпека та ліцензування

| Змінна | За замовчуванням | Призначення |
| --- | --- | --- |
| `NOVUS_AGENT_STATE_FILE` | `/etc/novus/agent.yaml` | Зашифрований AES-256-GCM файл стану сполучення (застарілий псевдонім: `NOVUS_AGENT_STATE_PATH`) |
| `NOVUS_AGENT_STATE_ENCRYPTION_KEY` | *(порожньо)* | Ключ шифрування для `agent.yaml` (обов’язковий у промисловій експлуатації) |
| `NOVUS_AGENT_PAIRING_TOKEN_TTL_MINUTES` | `15` | TTL токена сполучення (значення `< 1` повертаються до `15`) |
| `NOVUS_AGENT_ALLOWED_CLOCK_SKEW_SECONDS` | `15` | Максимальне розходження годинників для запитів із підписом HMAC |
| `NOVUS_AGENT_RATE_LIMIT_PER_MINUTE` | `600` | Обмеження частоти запитів на одну панель |
| `NOVUS_AGENT_RATE_LIMIT_BURST` | `120` | Ємність сплесків алгоритму token-bucket |
| `NOVUS_AGENT_AUDIT_LOG_ENABLED` | `true` | Структуроване журналювання аудиту безпеки у форматі JSON-lines у stderr |
| `NOVUS_AGENT_INGRESS_SIGNING_SECRET` | *(не задано)* | Окремий секрет для підпису вхідних SFTP-запитів (резервний перехід до `NOVUS_AGENT_SHARED_SECRET` / `AGENT_SHARED_SECRET`) |
| `NOVUS_AGENT_SHARED_SECRET` | *(не задано)* | Спільний майстер-секрет для сумісності (застарілий псевдонім: `AGENT_SHARED_SECRET`) |
| `NOVUS_LICENSE_ENFORCEMENT` | `off` | `off` (не задано) вимикає перевірки комерційної ліцензії; `on` або будь-яке інше непорожнє значення вмикає перевірку ліцензії Ed25519 |
| `NOVUS_AGENT_LICENSE_FILE` | `/etc/novus/secrets/novus-license.token` | Шлях до файлу токена ліцензії Ed25519 |

## 4. VFS, середовище виконання, Docker, резервні копії та телеметрія

| Змінна | За замовчуванням | Призначення |
| --- | --- | --- |
| `NOVUS_AGENT_DOCKER_SOCKET` | `/var/run/docker.sock` | Шлях до сокета Docker Engine |
| `NOVUS_AGENT_VFS_POLICY_MODE` | `scoped_runtime` | `scoped_runtime` (лише кореневі каталоги томів) або `host_admin` (`/` — лише явно, виводить попередження) |
| `NOVUS_AGENT_VFS_SCOPED_ROOTS` | `/var/lib/novus/volumes/games,/var/lib/novus/volumes/service,/var/lib/novus/volumes/web` | Дозволені кореневі каталоги в режимі `scoped_runtime` (застарілий псевдонім: `NOVUS_AGENT_VFS_ALLOWED_ROOTS`) |
| `NOVUS_AGENT_VFS_UPLOAD_DIR` | `/var/lib/novus/uploads` | Проміжний каталог для відновлюваних завантажень |
| `NOVUS_AGENT_VFS_WORK_DIR` | `/var/lib/novus/work` | Тимчасовий каталог для операцій з архівами та файлами |
| `NOVUS_AGENT_VFS_EXTRACT_MAX_ARCHIVE_BYTES` | `536870912` (512 MiB) | Максимальний розмір стисненого архіву |
| `NOVUS_AGENT_VFS_EXTRACT_MAX_ENTRIES` | `10000` | Максимальна кількість записів в архіві |
| `NOVUS_AGENT_VFS_EXTRACT_MAX_ENTRY_BYTES` | `1073741824` (1 GiB) | Максимальний розмір одного розпакованого файлу |
| `NOVUS_AGENT_VFS_EXTRACT_MAX_OUTPUT_BYTES` | `4294967296` (4 GiB) | Максимальний сумарний розмір розпакованих даних |
| `NOVUS_AGENT_VFS_UPLOAD_MAX_BYTES` | `10737418240` (10 GiB) | Максимальний розмір сеансу завантаження VFS |
| `NOVUS_AGENT_VFS_UPLOAD_MAX_CHUNK_BYTES` | `4194304` (4 MiB) | Максимальний розмір одного фрагмента завантаження |
| `NOVUS_AGENT_SSL_CERT_DIR` | `/etc/novus/certs` | Каталог керованих сертифікатів SSL |
| `NOVUS_AGENT_BACKUP_DIR` | `/var/lib/novus/backups` | Локальна робоча область резервних копій |
| `NOVUS_AGENT_TELEMETRY_DISK_MOUNT` | `/` | Точка монтування для зняття телеметрії диска |
| `OTEL_SDK_DISABLED` | `true` (за замовчуванням всередині обгортки Docker) | Керує OpenTelemetry SDK всередині контейнерів |

## 5. Керування оболонкою PTY

| Змінна | За замовчуванням | Призначення |
| --- | --- | --- |
| `NOVUS_AGENT_PTY_SHELL` | `/bin/bash` | Інтерактивна оболонка за замовчуванням |
| `NOVUS_AGENT_PTY_CWD` | `/` | Робочий каталог за замовчуванням |
| `NOVUS_AGENT_PTY_ALLOWED_SHELLS` | 10 шляхів (`/bin` і `/usr/bin` для `bash`, `sh`, `zsh`, `dash`, `ash`) | Дозволені виконувані файли PTY |

## 6. Прапорці функцій перевстановлення та міжвузлового перенесення екземплярів

| Змінна | За замовчуванням | Призначення |
| --- | --- | --- |
| `NOVUS_AGENT_REINSTALL_EXECUTION_ENABLED` | **`true`** | Вмикає виконання перевстановлення зі збереженням даних (`Preserving Reinstall`) |
| `NOVUS_AGENT_INSTANCE_TRANSFER_EXPORT_ENABLED` | **`false`** | Етап експортного потоку на вихідному вузлі |
| `NOVUS_AGENT_INSTANCE_TRANSFER_STAGE_ENABLED` | **`false`** | Проміжне розміщення на цільовому вузлі |
| `NOVUS_AGENT_INSTANCE_TRANSFER_PUBLISH_ENABLED` | **`false`** | Публікація перенесеного тому |
| `NOVUS_AGENT_INSTANCE_TRANSFER_CONTAINER_ENABLED` | **`false`** | Підготовка й активація перенесеного контейнера |
| `NOVUS_AGENT_INSTANCE_TRANSFER_RETURN_STAGE_ENABLED` | **`false`** | Проміжне розміщення під час зворотного перенесення |
| `NOVUS_AGENT_INSTANCE_TRANSFER_RETURN_APPLY_ENABLED` | **`false`** | Застосування зворотного перенесення |
| `NOVUS_AGENT_INSTANCE_TRANSFER_BRIDGE_ENABLED` | **`false`** | Мостовий транспорт перенесення |
| `NOVUS_AGENT_INSTANCE_TRANSFER_LOOPBACK_TCP_ENABLED` | **`false`** | Режим перенесення через loopback TCP |

## 7. Квоти ВМ, видимість консолі та розміщення (`runtime_surface`)

| Змінна | За замовчуванням | Призначення |
| --- | --- | --- |
| `NOVUS_VM_TEMPLATE_MAX_VCPU` | за політикою | Максимум vCPU на шаблонну ВМ |
| `NOVUS_VM_TEMPLATE_MAX_MEMORY_MIB` | за політикою | Максимум ОЗП (MiB) на шаблонну ВМ |
| `NOVUS_VM_TEMPLATE_MAX_DISK_MIB` | за політикою | Максимум диска (MiB) на шаблонну ВМ |
| `NOVUS_VM_TEMPLATE_MAX_VMS` | за політикою | Максимум шаблонних ВМ на вузлі |
| `NOVUS_VM_SNAPSHOT_MAX_PER_VM` | за політикою | Максимум знімків на одну ВМ |
| `NOVUS_VM_TEMPLATE_QUOTA_POLICY_PATH` | `/etc/novus/runtime-vm-quota-policy.json` | Перевизначення шляху до JSON-файлу політики квот ВМ |
| `NOVUS_VM_CONSOLE_PREFERRED_ENDPOINT_KIND` | за політикою | Бажаний тип кінцевої точки консолі ВМ |
| `NOVUS_VM_CONSOLE_EXPOSE_GRAPHICS_ENDPOINTS` | за політикою | Чи публікувати кінцеві точки графічної консолі |
| `NOVUS_VM_CONSOLE_ENDPOINT_VISIBILITY_PROFILE` | за політикою | Фільтр видимості для метаданих консолі |
| `NOVUS_PLACEMENT_DISK_PATH` | `/` | Шлях до диска, що оцінюється для розміщення у федерації |
| `NOVUS_NODE_TAGS` | *(порожньо)* | Теги розміщення через кому, що анонсуються вузлом |

## 8. Вихідний обробник панелі, хмарний OAuth, ACME та systemd

| Змінна | За замовчуванням | Призначення |
| --- | --- | --- |
| `NOVUS_AGENT_PANEL_URL` | *(порожньо)* | Базовий URL панелі для `panel_command_worker` і резервного значення Origin для WS |
| `NOVUS_AGENT_PANEL_TOKEN` | *(порожньо)* | Необов’язковий bearer-токен панелі для `panel_command_worker` |
| `NOVUS_ID_ISSUER` | *(порожньо)* | URL видавця OIDC, що використовується в потоках OAuth `pkg/cloudvfs` |
| `NOVUS_ID_OAUTH_CLIENT_ID` | *(порожньо)* | Ідентифікатор клієнта OAuth, що використовується в `pkg/cloudvfs` |
| `NOVUS_CLOUDFLARE_API_TOKEN` | *(порожньо)* | API-токен Cloudflare DNS для `pkg/acme` (резервні: `CLOUDFLARE_API_TOKEN`, `CF_API_TOKEN`) |
| `NOTIFY_SOCKET` | *(systemd)* | Шлях до Unix-сокета, що використовується `sd_notify` (`READY=1`, `WATCHDOG=1`) |
| `WATCHDOG_USEC` | *(systemd)* | Інтервал watchdog у мікросекундах; демон надсилає пінг кожні `WATCHDOG_USEC / 2` (за замовчуванням 30 с) |
| `PORT` | *(не задано)* | Загальний резервний порт середовища виконання, який перевіряється в окремих допоміжних шляхах |

## 9. Діагностичні змінні `novus-grpc-probe`

Використовуються як значення за замовчуванням, якщо прапорці CLI не передано до `novus-grpc-probe`:

- `NOVUS_AGENT_GRPC_ENDPOINT` (`-endpoint`, за замовчуванням `127.0.0.1:9443`)
- `NOVUS_PANEL_UUID` (`-panel-uuid`)
- `AGENT_SHARED_SECRET` (`-master-secret`)
- `NOVUS_LOCAL_AGENT_ID` (`-node-uuid`, за замовчуванням `local`)

## 10. Файли політик і стану середовища виконання

| Шлях | Призначення |
| --- | --- |
| `/etc/novus/agent.yaml` | Зашифрований AES-256-GCM стан сполучення (`agent_uuid`, `panel_uuid`, майстер-секрет, токени сполучення) |
| `/etc/novus/os_lifecycle_policy.json` | Політика оновлень та обслуговування ОС |
| `/etc/novus/runtime-vm-quota-policy.json` | Політика квот ВМ і профілю консолі |
| `/etc/novus/vm-templates` | Каталог шаблонів ВМ |
| `/etc/novus/secrets/novus-license.token` | Токен ліцензії Ed25519 (за ввімкненої перевірки ліцензій) |
| `<dirname(state)>/reinstall-receipts` | Довговічні квитанції перевстановлення зі збереженням даних |
| `/var/backups/novus/cloud_mounts/local_vault/NOVUS_BACKUPS` | Локальне дзеркало сховища cloud-VFS |

## 11. Застарілі псевдоніми змінних середовища

| Застарілий псевдонім | Канонічний ключ | Поведінка |
| --- | --- | --- |
| `NOVUS_AGENT_STATE_PATH` | `NOVUS_AGENT_STATE_FILE` | Якщо задано обидві змінні, пріоритет має канонічний ключ; виводиться попередження про застарілість |
| `NOVUS_AGENT_VFS_ALLOWED_ROOTS` | `NOVUS_AGENT_VFS_SCOPED_ROOTS` | Пріоритет має канонічний ключ; передбачає `scoped_runtime`, якщо `NOVUS_AGENT_VFS_POLICY_MODE` не задано |
| `AGENT_SHARED_SECRET` | `NOVUS_AGENT_SHARED_SECRET` | Резервний псевдонім для сумісності |
