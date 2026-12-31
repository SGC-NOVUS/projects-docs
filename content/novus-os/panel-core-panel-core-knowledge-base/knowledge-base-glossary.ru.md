---
id: knowledge-base-glossary
cluster: novus-os
category: panel-core-panel-core-knowledge-base
order: 10
status: active
version: 0.12.1-dev
title: "Глоссарий (A–Z)"
description: "Исчерпывающий алфавитный глоссарий A–Z идентификаторов NOVUS-OS, криптографических артефактов, режимов выполнения, cookie-файлов, протоколов, ролей и внутренних механизмов Go/Vue."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/knowledge-base/glossary.md
managed_by: sync_private_docs
---
# Глоссарий (A–Z)

Каждая статья напрямую соответствует проверенному исходному коду в `panel-core`, `agent-core`, `installer` и `modules`.

## A
- **`__Host-novus-session`** — cookie-файл с флагами `HttpOnly` и `Secure`, устанавливаемый `novus-panel` для аутентифицированных сессий браузера (заменяет устаревший PHP `sgc_sso`).
- **`__Host-novus_id_session`** — cookie-файл с флагами `HttpOnly` и `Secure`, устанавливаемый автономным `novus-id` для портала учётной записи (`https://id.domain.com/account`).
- **`active.pem`** — закрытый ключ RSA-2048 PKCS#8 (`/etc/novus/id-go/active.pem`, `0600 novus_id:novus_id`) для подписи токенов OIDC (`RS256`).
- **`AgentUUID`** — UUIDv7 по стандарту RFC 9562, однозначно идентифицирующий экземпляр `novus-agent` в `agent.yaml` и `panel_nodes`.
- **`agent.yaml`** — зашифрованный с помощью AES-256-GCM конверт привязки (`/etc/novus/agent.yaml`, `0600`), хранящий состояние привязки, блокировку `panel_uuid`, главный секрет HMAC и хешированные одноразовые токены привязки. Не является конфигурационным файлом демона.
- **`allowedPanelModules`** — Go-карта соответствия разрешений пунктам бокового меню в `core-go/internal/domains/security/delivery/http/handlers.go`, вычисляющая видимые модули для `/api/auth/permissions-manifest` (включает `terminal` для `platform.terminal.access` и `instance.console`).

## B
- **`backup.dispatch.durable.v1`** — возможность, объявляемая исходящим воркером `panel_command_worker` в `novus-agent` для надёжного (durable) выполнения резервного копирования.

## C
- **Conflict Guard (`conflicts.go`)** — этап валидации, добавленный в `agent-core` `v0.8.1-dev`, отклоняющий дублирующиеся `server_name`, дублирующиеся `default_server` и конфликтующие директивы `limit_req_zone` перед применением конфигураций Nginx.

## D
- **Data-Plane (`agent-core`)** — привилегированный локальный Go-демон на хосте, выполняющий подписанные операции без браузерного UI, БД панели или движка политик IAM.
- **`db_manager`** — предзаполненная роль уровня баз данных (наследует `viewer`; **изначально не имеет прямых выдач `role_permissions`** в `0014`/`0042` — назначайте явно).
- **DEK / KEK** — шаблон Data Encryption Key / Key Encryption Key, защищающий `node.kek` и `master.sealed`.

## E
- **`enforce_panel_login`** — динамический переключатель `panel_settings` (`a8d7e8e`), перенаправляющий неаутентифицированные запросы к панели на SSO. Обход для аварийного восстановления (`break-glass`) выполняется через `/login?local=1`.
- **`ExecuteWebsiteIntent`** — подписанный gRPC RPC в `NovusAgent`, отправляющий 167 различных ограниченных областью видимости хост-интентов (`vhost.*`, `ssl.*`, `php.*`, `database.*`, `backup.*`, `firewall.*`, `fail2ban.*`, `storage.*`, `supervisor.*`, `matrix.deploy` и т. д.).

## F
- **Federation Dispatch** — семейство подписанных RPC (`RuntimePlacementFederationDispatch*`), координирующее размещение рабочих нагрузок на нескольких привязанных узлах.

## G
- **`global_admin`** — предзаполненная глобальная административная роль (наследует `admin`). Назначается `NID-0000000` в `novus-installer` `v0.2.4-dev+`, чтобы вход по паролю при первичной загрузке работал без предварительно привязанного Passkey.

## H
- **`host_admin` (VFS Mode)** — явное включение `NOVUS_AGENT_VFS_POLICY_MODE=host_admin`, расширяющее корневые каталоги VFS до `/` (выводит предупреждение при запуске). Для обычных нагрузок используется `scoped_runtime`.
- **HMAC-SHA256 Signing** — заголовок аутентификации запроса (`x-signature`), вычисляемый от сырой полезной нагрузки protobuf (или JSON-тела HTTP-зонда), конкатенированной с `x-request-timestamp`.

## I
- **IAM / OIM** — управление идентификацией и доступом / оперативное управление идентификацией (`core-go/internal/domains/iam`), обеспечивающее статические роли, 53 предзаполненных разрешения, динамические списки разрешённых IP, правила доступа VFS и step-up MFA.
- **IMS** — система управления инцидентами (`core-go/internal/domains/ims`, БД `novus_sd`, UI `/service-desk`), также обслуживающая `POST /api/ims/service-desk/archive`.
- **Instance** — управляемая контейнерная рабочая нагрузка Docker (`game`, `service` или `web`) с постоянным томом в `/var/lib/novus/volumes/{games,service,web}`.
- **`is_trusted = false`** — SQL-ограничение `CHECK` для пользовательских приложений OAuth2 (`0082`), принудительно требующее явного окна согласия OAuth.

## J
- **JWKS (`jwks.json`)** — набор ключей JSON Web Key Set по адресу `https://id.domain.com/.well-known/jwks.json`, поддерживающий ротацию без простоев через `NOVUS_ID_RETIRED_JWKS_FILE` / `NOVUS_ID_RETIRED_PUBLIC_KEYS`.

## M
- **`master.sealed`** — привязанный к оборудованию 32-байтный главный ключ Control-Plane, запечатанный с помощью AES-256-GCM (`/etc/novus/secrets/master.sealed`, `0640 root:novus`), передаваемый через systemd `LoadCredential=`.
- **Matrix** — декларативный шаблон конфигурации сервера (`SGC-NOVUS/matrices`). Интент `matrix.deploy` работает через подписанный gRPC; редактор матриц в UI отложен до v1.1.
- **mTLS (Mutual TLS)** — аутентификация TLS 1.3, проверяющая сертификаты X.509 как `novus-agent`, так и `novus-panel` (`NOVUS_AGENT_GRPC_CLIENT_CA`).

## N
- **`NGP` / `NOD` / `SVC` / `WEB` / `GRP` / `TRX` / `TCK` / `MSG` / `AUD` / `MTX` / `DOC` / `SES`** — монотонные публичные префиксы номенклатуры (`novus_id.nomenclature_sequences` + `nomenclature_counters`, `0015`–`0018`).
- **`NID` / `NID-0000000`** — канонический идентификатор пользователя NOVUS-ID. `novus-installer` `v0.2.4-dev+` резервирует `NID-0000000` для начальной учётной записи `global_admin`.
- **`nid_app_` / `nsec_`** — генерируемые префиксы для пользовательских приложений OAuth2 с самообслуживанием (`0082`): `nid_app_` + 24 hex-символа (идентификатор клиента), `nsec_` + 48 hex-символов (секрет клиента, отображается один раз, хранится в виде bcrypt cost 10).
- **`node.kek`** — 32-байтный ключ шифрования ключей (Key Encryption Key) в кодировке base64 (`/etc/novus/panel-go/node.kek`, `0600 novus:novus`), шифрующий gRPC-секреты узлов в `novus_os`.
- **`novus-id`** — автономный Go-провайдер идентификации OIDC/OAuth 2.0 (`127.0.0.1:18086`, БД `novus_id`, code `2m`, access `5m`, refresh `24h`).
- **`NOVUS_HYBRID_AUTO_UNSEAL_V1`** — конверт запечатывания, привязывающий `master.sealed` к `SHA-256(machine_id + primary_mac)`.
- **`npair_<uuidv7>_<b64>`** — одноразовый токен привязки узла, выпускаемый командой `novus-agent generate-pairing-token`; в `agent.yaml` сохраняется только его хеш SHA-256.

## O
- **`operator`** — предзаполненная глобальная роль (наследует `viewer`) для ежедневного операционного управления экземплярами, веб-сайтами, резервными копиями, файлами, мониторингом и инцидентами.

## P
- **`panel_command_worker`** — исходящий воркер внутри `novus-agent`, забирающий и подтверждающий задачи `scheduler.task.execute`, `backup.dispatch` и `monitoring.probe.execute`.
- **`panel_nodes`** — таблица PostgreSQL в `novus_os`, хранящая зарегистрированные узлы агентов и запечатанные с помощью KEK секреты gRPC.
- **`PanelUUID`** — UUIDv7, идентифицирующий экземпляр `novus-panel`, зафиксированный внутри `agent.yaml` привязанных агентов.
- **PKCE (`S256`)** — механизм Proof Key for Code Exchange, обязательный для потоков авторизации OAuth 2.0 / OIDC.
- **Preserving Reinstall** — пересборка среды выполнения контейнера с сохранением постоянных пользовательских томов через надёжные квитанции (`reinstall-receipts`).

## R
- **Rclone Crypt (Zero-Knowledge)** — хранилище резервных копий с клиентским шифрованием AES-256-GCM, настраиваемое через `backups-storage-wizard` (храните ключ восстановления офлайн).
- **`reconciling`** — переходное состояние, когда экземпляр проходит этапы Preserving Reinstall или переноса между узлами.
- **`ReplayGuard`** — защита в оперативной памяти в `agent-core`, отклоняющая повторные подписи HMAC в пределах `NOVUS_AGENT_ALLOWED_CLOCK_SKEW_SECONDS` (`15s`).
- **Restore Drill** — автоматическая проверка целостности резервных копий (`restore_drill_worker` / `GoRestoreDrill.vue`) путём восстановления в изолированную цель и последующей очистки.

## S
- **`scoped_runtime` (VFS Mode)** — режим изоляции файловой системы `novus-agent` по умолчанию, ограничивающий доступ каталогом `/var/lib/novus/volumes/{games,service,web}` с защитой от побега через символические ссылки.
- **`sd_notify`** — протокол готовности (`READY=1`) и сторожевого таймера (`WATCHDOG=1`) systemd, реализованный в `agent-core` (`Type=notify`, `WatchdogSec=30`).
- **`SECURITY DEFINER`** — атрибут функции PostgreSQL, выполняемой с привилегиями владельца и зафиксированным `search_path` (`0062`, `0069`, `0082`).
- **`server_admin`** — предзаполненная роль уровня сервера (наследует `operator`), ограниченная назначенными серверами.
- **`softCleanup`** — неразрушающая процедура отката в `novus-installer`, удаляющая бинарные файлы и конфигурации Go без удаления баз данных или системных пакетов.
- **`sso_external`** — категория в `panel_settings`, хранящая динамическую конфигурацию внешнего OIDC с горячей перезагрузкой (`628aa8d`).
- **Step-Up (`423 step_up_required`)** — шлюз повторной проверки свежего 6-значного кода TOTP MFA перед выполнением чувствительных операций.
- **`stepUpModules`** — поле в `/api/auth/permissions-manifest`, управляющее диалогами блокировки в боковом меню (`dashboard`, `databases`).
- **`system_admin`** — высшая предзаполненная глобальная роль (наследует `global_admin`). Строго требует предварительно привязанного WebAuthn Passkey (иначе возвращается `identity_mfa_unavailable`).

## U
- **UUIDv7** — упорядоченный по времени идентификатор RFC 9562, используемый в качестве внутреннего первичного ключа во всей NOVUS-OS.

## V
- **VFS** — абстракция виртуальной файловой системы (`pkg/vfs` в `agent-core`, UI `/files` в `panel-core`).
- **`vfs_access_rules`** — таблица PostgreSQL (`0014`), определяющая ограничения префиксов путей `ro`/`rw` для пользователей и ролей на каждом узле (`*` или UUIDv7).
- **`viewer`** — базовая глобальная роль только для чтения.

## W
- **WAN Billing Cycle** — периодический учёт трафика сетевых интерфейсов, собираемый `agent-core/internal/modules/network` и синхронизируемый через `runNetworkCycles` (настраивается в `NodeNetworkQuotaModal.vue`).
