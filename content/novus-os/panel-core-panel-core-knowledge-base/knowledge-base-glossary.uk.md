---
id: knowledge-base-glossary
cluster: novus-os
category: panel-core-panel-core-knowledge-base
order: 10
status: active
version: 0.12.1-dev
title: "Глосарій (A–Z)"
description: "Вичерпний алфавітний глосарій A–Z ідентифікаторів NOVUS-OS, криптографічних артефактів, режимів виконання, файлів cookie, протоколів, ролей і внутрішніх механізмів Go/Vue."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/knowledge-base/glossary.md
managed_by: sync_private_docs
---
# Глосарій (A–Z)

Кожна стаття безпосередньо відповідає перевіреному вихідному коду в `panel-core`, `agent-core`, `installer` та `modules`.

## A
- **`__Host-novus-session`** — файл cookie з прапорцями `HttpOnly` і `Secure`, який встановлює `novus-panel` для автентифікованих сесій браузера (замінює застарілий PHP `sgc_sso`).
- **`__Host-novus_id_session`** — файл cookie з прапорцями `HttpOnly` і `Secure`, який встановлює автономний `novus-id` для порталу облікового запису (`https://id.domain.com/account`).
- **`active.pem`** — закритий ключ RSA-2048 PKCS#8 (`/etc/novus/id-go/active.pem`, `0600 novus_id:novus_id`), що підписує токени OIDC (`RS256`).
- **`AgentUUID`** — UUIDv7 за стандартом RFC 9562, що однозначно ідентифікує екземпляр `novus-agent` у `agent.yaml` і `panel_nodes`.
- **`agent.yaml`** — зашифрований за допомогою AES-256-GCM конверт прив'язки (`/etc/novus/agent.yaml`, `0600`), який зберігає стан прив'язки, блокування `panel_uuid`, головний секрет HMAC і хешовані одноразові токени прив'язки. Не є конфігураційним файлом демона.
- **`allowedPanelModules`** — Go-мапа відповідності дозволів пунктам бічного меню в `core-go/internal/domains/security/delivery/http/handlers.go`, що обчислює видимі модулі для `/api/auth/permissions-manifest` (включає `terminal` для `platform.terminal.access` і `instance.console`).

## B
- **`backup.dispatch.durable.v1`** — можливість, яку оголошує вихідний воркер `panel_command_worker` у `novus-agent` для надійного (durable) виконання резервного копіювання.

## C
- **Conflict Guard (`conflicts.go`)** — етап валідації, доданий в `agent-core` `v0.8.1-dev`, що відхиляє дубльовані `server_name`, дубльовані `default_server` і конфліктні директиви `limit_req_zone` перед застосуванням конфігурацій Nginx.

## D
- **Data-Plane (`agent-core`)** — привілейований локальний Go-демон на хості, що виконує підписані операції без браузерного UI, БД панелі чи рушія політик IAM.
- **`db_manager`** — попередньо заповнена роль рівня баз даних (успадковує `viewer`; **початково не має прямих призначень `role_permissions`** у `0014`/`0042` — призначайте явно).
- **DEK / KEK** — шаблон Data Encryption Key / Key Encryption Key, що захищає `node.kek` і `master.sealed`.

## E
- **`enforce_panel_login`** — динамічний перемикач `panel_settings` (`a8d7e8e`), що перенаправляє неавтентифіковані запити до панелі на SSO. Обхід для аварійного відновлення (`break-glass`) виконується через `/login?local=1`.
- **`ExecuteWebsiteIntent`** — підписаний gRPC RPC у `NovusAgent`, що надсилає 167 різних обмежених областю видимості хост-інтентів (`vhost.*`, `ssl.*`, `php.*`, `database.*`, `backup.*`, `firewall.*`, `fail2ban.*`, `storage.*`, `supervisor.*`, `matrix.deploy` тощо).

## F
- **Federation Dispatch** — сімейство підписаних RPC (`RuntimePlacementFederationDispatch*`), що координує розміщення робочих навантажень на кількох прив'язаних вузлах.

## G
- **`global_admin`** — попередньо заповнена глобальна адміністративна роль (успадковує `admin`). Призначається `NID-0000000` у `novus-installer` `v0.2.4-dev+`, щоб вхід за паролем під час початкового завантаження працював без попередньо зареєстрованого Passkey.

## H
- **`host_admin` (VFS Mode)** — явне увімкнення `NOVUS_AGENT_VFS_POLICY_MODE=host_admin`, що розширює кореневі каталоги VFS до `/` (записує попередження під час запуску). Для звичайних навантажень використовується `scoped_runtime`.
- **HMAC-SHA256 Signing** — заголовок автентифікації запиту (`x-signature`), обчислений від сирого корисного навантаження protobuf (або JSON-тіла HTTP-зонда), конкатенованого з `x-request-timestamp`.

## I
- **IAM / OIM** — керування ідентифікацією та доступом / оперативне керування ідентифікацією (`core-go/internal/domains/iam`), що забезпечує статичні ролі, 53 попередньо заповнені дозволи, динамічні списки дозволених IP, правила доступу VFS і step-up MFA.
- **IMS** — система керування інцидентами (`core-go/internal/domains/ims`, БД `novus_sd`, UI `/service-desk`), що також обслуговує `POST /api/ims/service-desk/archive`.
- **Instance** — кероване контейнерне робоче навантаження Docker (`game`, `service` або `web`) із постійним томом у `/var/lib/novus/volumes/{games,service,web}`.
- **`is_trusted = false`** — SQL-обмеження `CHECK` для користувацьких застосунків OAuth2 (`0082`), що примусово вимагає явного запиту згоди OAuth.

## J
- **JWKS (`jwks.json`)** — набір ключів JSON Web Key Set за адресою `https://id.domain.com/.well-known/jwks.json`, що підтримує ротацію без простоїв через `NOVUS_ID_RETIRED_JWKS_FILE` / `NOVUS_ID_RETIRED_PUBLIC_KEYS`.

## M
- **`master.sealed`** — прив'язаний до обладнання 32-байтний головний ключ Control-Plane, запечатаний за допомогою AES-256-GCM (`/etc/novus/secrets/master.sealed`, `0640 root:novus`), що передається через systemd `LoadCredential=`.
- **Matrix** — декларативний шаблон конфігурації сервера (`SGC-NOVUS/matrices`). Інтент `matrix.deploy` працює через підписаний gRPC; редактор матриць в UI відкладено до v1.1.
- **mTLS (Mutual TLS)** — автентифікація TLS 1.3, що перевіряє сертифікати X.509 як `novus-agent`, так і `novus-panel` (`NOVUS_AGENT_GRPC_CLIENT_CA`).

## N
- **`NGP` / `NOD` / `SVC` / `WEB` / `GRP` / `TRX` / `TCK` / `MSG` / `AUD` / `MTX` / `DOC` / `SES`** — монотонні публічні префікси номенклатури (`novus_id.nomenclature_sequences` + `nomenclature_counters`, `0015`–`0018`).
- **`NID` / `NID-0000000`** — канонічний ідентифікатор користувача NOVUS-ID. `novus-installer` `v0.2.4-dev+` резервує `NID-0000000` для початкового облікового запису `global_admin`.
- **`nid_app_` / `nsec_`** — згенеровані префікси для користувацьких застосунків OAuth2 із самообслуговуванням (`0082`): `nid_app_` + 24 hex-символи (ідентифікатор клієнта), `nsec_` + 48 hex-символів (секрет клієнта, показується один раз, зберігається як bcrypt cost 10).
- **`node.kek`** — 32-байтний ключ шифрування ключів (Key Encryption Key) у кодуванні base64 (`/etc/novus/panel-go/node.kek`, `0600 novus:novus`), що шифрує gRPC-секрети вузлів у `novus_os`.
- **`novus-id`** — автономний Go-провайдер ідентифікації OIDC/OAuth 2.0 (`127.0.0.1:18086`, БД `novus_id`, code `2m`, access `5m`, refresh `24h`).
- **`NOVUS_HYBRID_AUTO_UNSEAL_V1`** — конверт запечатування, що прив'язує `master.sealed` до `SHA-256(machine_id + primary_mac)`.
- **`npair_<uuidv7>_<b64>`** — одноразовий токен прив'язки вузла, що випускається командою `novus-agent generate-pairing-token`; у `agent.yaml` зберігається лише його хеш SHA-256.

## O
- **`operator`** — попередньо заповнена глобальна роль (успадковує `viewer`) для щоденного операційного керування екземплярами, вебсайтами, резервними копіями, файлами, моніторингом та інцидентами.

## P
- **`panel_command_worker`** — вихідний воркер усередині `novus-agent`, що забирає та підтверджує завдання `scheduler.task.execute`, `backup.dispatch` і `monitoring.probe.execute`.
- **`panel_nodes`** — таблиця PostgreSQL у `novus_os`, що зберігає зареєстровані вузли агентів і запечатані за допомогою KEK секрети gRPC.
- **`PanelUUID`** — UUIDv7, що ідентифікує екземпляр `novus-panel`, зафіксований усередині `agent.yaml` прив'язаних агентів.
- **PKCE (`S256`)** — механізм Proof Key for Code Exchange, обов'язковий для потоків авторизації OAuth 2.0 / OIDC.
- **Preserving Reinstall** — перезбирання середовища виконання контейнера зі збереженням постійних користувацьких томів через надійні квитанції (`reinstall-receipts`).

## R
- **Rclone Crypt (Zero-Knowledge)** — сховище резервних копій із клієнтським шифруванням AES-256-GCM, яке налаштовується через `backups-storage-wizard` (зберігайте ключ відновлення офлайн).
- **`reconciling`** — перехідний стан, коли екземпляр проходить етапи Preserving Reinstall або перенесення між вузлами.
- **`ReplayGuard`** — захист в оперативній пам'яті в `agent-core`, що відхиляє повторні підписи HMAC у межах `NOVUS_AGENT_ALLOWED_CLOCK_SKEW_SECONDS` (`15s`).
- **Restore Drill** — автоматична перевірка цілісності резервних копій (`restore_drill_worker` / `GoRestoreDrill.vue`) шляхом відновлення в ізольовану ціль і подальшого очищення.

## S
- **`scoped_runtime` (VFS Mode)** — типовий режим ізоляції файлової системи `novus-agent`, що обмежує доступ каталогом `/var/lib/novus/volumes/{games,service,web}` із захистом від виходу через символічні посилання.
- **`sd_notify`** — протокол готовності (`READY=1`) і сторожового таймера (`WATCHDOG=1`) systemd, реалізований в `agent-core` (`Type=notify`, `WatchdogSec=30`).
- **`SECURITY DEFINER`** — атрибут функції PostgreSQL, що виконується з привілеями власника та зафіксованим `search_path` (`0062`, `0069`, `0082`).
- **`server_admin`** — попередньо заповнена роль рівня сервера (успадковує `operator`), обмежена призначеними серверами.
- **`softCleanup`** — неруйнівна процедура відкату в `novus-installer`, що видаляє бінарні файли та конфігурації Go без видалення баз даних чи системних пакетів.
- **`sso_external`** — категорія в `panel_settings`, що зберігає динамічну конфігурацію зовнішнього OIDC із гарячим перезавантаженням (`628aa8d`).
- **Step-Up (`423 step_up_required`)** — шлюз повторної перевірки свіжого 6-значного коду TOTP MFA перед виконанням чутливих операцій.
- **`stepUpModules`** — поле в `/api/auth/permissions-manifest`, що керує діалогами блокування в бічному меню (`dashboard`, `databases`).
- **`system_admin`** — найвища попередньо заповнена глобальна роль (успадковує `global_admin`). Суворо вимагає попередньо зареєстрованого WebAuthn Passkey (інакше повертається `identity_mfa_unavailable`).

## U
- **UUIDv7** — упорядкований за часом ідентифікатор RFC 9562, що використовується як внутрішній первинний ключ в усій NOVUS-OS.

## V
- **VFS** — абстракція віртуальної файлової системи (`pkg/vfs` в `agent-core`, UI `/files` у `panel-core`).
- **`vfs_access_rules`** — таблиця PostgreSQL (`0014`), що визначає обмеження префіксів шляхів `ro`/`rw` для користувачів і ролей на кожному вузлі (`*` або UUIDv7).
- **`viewer`** — базова глобальна роль лише для читання.

## W
- **WAN Billing Cycle** — періодичний облік трафіку мережевих інтерфейсів, що збирається `agent-core/internal/modules/network` і синхронізується через `runNetworkCycles` (налаштовується в `NodeNetworkQuotaModal.vue`).
