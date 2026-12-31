---
id: panel-core-architecture
cluster: novus-os
category: panel-core-panel-core-architecture
order: 10
status: active
version: 0.12.1-dev
title: Системная архитектура NOVUS-OS
description: Полная архитектура Go Control-Plane (novus-panel, novus-id, novus-agent,
  PostgreSQL 18, Nginx) с диаграммами последовательностей для аутентификации, gRPC,
  PTY, VFS, резервного копирования, переноса и обновлений.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/architecture/ARCHITECTURE.md
managed_by: sync_private_docs
---
# Системная архитектура NOVUS-OS

NOVUS-OS придерживается строгого разделения между **Control-Plane** (`novus-panel` + `novus-id`), **Data-Plane** (`novus-agent`) и временным компонентом начальной загрузки (`novus-installer`).

## Топология системы

```mermaid
flowchart TB
  Browser["Operator / Client Browser"] -->|"HTTPS 443"| Nginx["Nginx Reverse Proxy (TLS 1.2/1.3, Rate Limits)"]
  Nginx -->|"panel.domain.com"| Panel["novus-panel (Go, 127.0.0.1:18087 / :18080)"]
  Nginx -->|"id.domain.com (/health -> 404)"| IdP["novus-id (Go OIDC IdP, 127.0.0.1:18086)"]

  Panel -->|"pgx/v5"| PG_OS["PostgreSQL 18: novus_os / novus_sd"]
  Panel -->|"pgx/v5"| PG_ID["PostgreSQL 18: novus_id"]
  IdP -->|"pgx/v5 (SELECT-only on oauth_clients + SECURITY DEFINER)"| PG_ID

  Panel -->|"gRPC TLS 1.3 / mTLS + HMAC-SHA256 (:9443)"| AgentLocal["novus-agent (Local Node)"]
  Panel -->|"gRPC TLS 1.3 / mTLS + HMAC-SHA256 (:9443)"| AgentRemote["novus-agent (Remote Node)"]
  AgentLocal -->|"Unix / TCP"| Docker["Docker Engine / Volumes / Nginx / VFS / SFTP"]
```

## Бинарные файлы Control-Plane (`core-go/cmd/`)

| Бинарный файл | Адрес по умолчанию | Встроенный фронтенд | Назначение |
| --- | --- | --- | --- |
| `novus-panel` | `:8081` (dev), `127.0.0.1:18080` (шаблон), `127.0.0.1:18087` (установщик) | `core-go/web/dist` (Vue 3.5 / PWA) | 597 маршрутов HTTP/WS в 24 доменах, 14–16 фоновых воркеров, gRPC-клиент агента, административный CLI |
| `novus-id` | `127.0.0.1:18086` (loopback обязателен) | `core-go/internal/domains/novusid/web/dist` + скомпилированные шаблоны писем | 80 маршрутов OIDC/аккаунтов, RS256 + PKCE S256, Passkeys, TOTP, самостоятельные приложения OAuth2 |
| `audit-go-openapi` | CLI | — | Строгая проверка паритета между регистрациями маршрутов Go и `openapi_3.1.yaml` |
| `novus-import-mounts` | CLI | — | Утилита для импорта определений точек монтирования хранилищ |

## 24 домена Go (`core-go/internal/domains/`)

| Домен | Число маршрутов (`novus-panel`) | Основные обязанности |
| --- | ---: | --- |
| `runtime` | 259 | Сайты, экземпляры, VFS, узлы, дашборд, агенты, Steam, хост-сайты, клиент, интеграции, планы резервного копирования, container-fs, вебхуки, реестр, брендинг, профиль, монтирования, модули, карты, файловые шлюзы, терминал, резервные копии, мониторинг, справочные опции, обслуживание, IMS, события |
| `security` | 44 | Локальный/панельный вход, TOTP MFA, WebAuthn Passkeys, API-ключи, вход через соцсети, OIDC SSO |
| `instances` | 33 | Жизненный цикл контейнеров, Preserving Reinstall, межузловой перенос, расписания питания, билеты PTY |
| `backups` | 33 | Планы резервного копирования, запуски, очистка по хранению, Restore Drill, скачивания |
| `transport` | 25 | Конечные точки транспорта агента (`/api/agent/*`, `/api/control/*`), получение/подтверждение команд |
| `novusidadmin` | 25 | `/api/novusid/admin/*` (19) + `/api/sso/*` (6), внешний OIDC и настройка TLS/Nginx в один клик |
| `users` | 20 | Каталог пользователей, приглашения, статусы, роли |
| `monitoring` | 19 | Пробы, оповещения, ленты статуса, использование WAN |
| `databases` | 19 | Управление PostgreSQL/MariaDB, экспорт, `restore/copy` |
| `profile` | 18 | Настройки профиля, аватары, связанные учётные записи |
| `iam` | 16 | Роли, разрешения, динамические группы политик OIM, проверки step-up |
| `setup` | 15 | Статус первоначальной настройки и справочные конечные точки |
| `scheduler` | 14 | Автоматическое планирование и диспетчеризация задач |
| `nomenclature` | 11 | Канонические идентификаторы (`NID`, `NGP`, `NOD`) и счётчики |
| `networkchannels` | 11 | Сетевые каналы, псевдонимы, выделение портов |
| `ims` | 11 | Серверная часть и архиватор системы управления инцидентами / Service Desk |
| `settings` | 7 | Настройки платформы (`panel_settings`, перезагружаемый без рестарта `sso_external`) |
| `branding` | 7 | Тема, название панели, логотип, шаблон заголовка |
| `agents` | 4 | Регистрация агентов, проверки работоспособности, проверки релизов |
| `dashboard` | 3 | Обзорные виджеты и сводки |
| `terminal` | 2 | Координация билетов и сессий терминала |
| `identity`, `events`, `novusid` | *(общие / 80 на `novus-id`)* | Примитивы идентификации, шина событий, автономный OIDC IdP |

*(Плюс `1` маршрут `/api/health` = **597** регистраций в `novus-panel` + **80** в `novus-id` = **677** всего.)*

## Ключевые последовательности взаимодействия

### 1. Аутентификация и SSO (`novus-panel` ↔ `novus-id` / внешний OIDC)

```mermaid
sequenceDiagram
  actor User
  participant Browser
  participant Panel as novus-panel
  participant IdP as novus-id (or External OIDC)
  participant DB as PostgreSQL (novus_id)

  User->>Browser: Open https://panel.domain.com
  alt enforce_panel_login=true / NOVUS_SSO_ONLY=true (no ?local=1)
    Panel-->>Browser: Redirect to /api/auth/sso/start
    Browser->>IdP: /oauth/authorize (Authorization Code + PKCE S256)
    IdP->>DB: Verify password / Passkey / TOTP
    IdP-->>Browser: 302 callback?code=...&state=...
    Browser->>Panel: GET /api/auth/sso/callback
    Panel->>IdP: POST /oauth/token (code_verifier)
    IdP-->>Panel: RS256 id_token + access_token
    Panel-->>Browser: Set __Host-novus-session (HttpOnly, Secure)
  else Local panel login (?local=1 or SSO optional)
    Browser->>Panel: POST /api/auth/panel/login (or Passkey)
    Panel->>DB: Verify bcrypt (dummy-hash timing guard) / WebAuthn
    Panel-->>Browser: Session cookie (or 423 step_up_required)
  end
```

### 2. Браузерный PTY-терминал по билету

```mermaid
sequenceDiagram
  actor Operator
  participant Panel as novus-panel
  participant Agent as novus-agent

  Operator->>Panel: POST /api/instances/{nid}/pty-ticket
  Panel-->>Operator: Single-use short-lived ticket
  Operator->>Panel: WS GET /ws/instances/{nid}/pty?ticket=...
  Panel->>Agent: gRPC NovusAgent.PtyStream (mTLS + HMAC) / WS relay
  Agent-->>Panel: PTY output bytes (allowed shell only)
  Panel-->>Operator: Binary terminal frames
```

### 3. Прямая потоковая загрузка VFS (выделенный HTTPS-слушатель)

```mermaid
sequenceDiagram
  actor Operator
  participant Panel as novus-panel
  participant Agent as novus-agent (Upload HTTPS)

  Operator->>Panel: Request single-use upload ticket
  Panel-->>Operator: Signed upload ticket + NOVUS_AGENT_UPLOAD_HTTPS_URL
  Operator->>Agent: POST /api/v1/vfs/stream-upload (HTTP/2 streaming + Origin)
  Agent->>Agent: Verify ticket + Origin + scoped_runtime path
  Agent-->>Operator: Upload result
```

### 4. Автоматическое резервное копирование и Restore Drill

```mermaid
sequenceDiagram
  participant Worker as backup_tick / restore_drill_worker
  participant Agent as novus-agent
  participant Vault as Local Vault / Cloud Storage

  Worker->>Agent: Signed backup.dispatch (panel_command_worker)
  Agent->>Vault: Write chunked snapshot
  Agent-->>Worker: ACK (backup.dispatch.durable.v1)
  Worker->>Agent: Restore Drill in isolated target
  Agent-->>Worker: Verification result + cleanup
```

### 5. Межузловой перенос и Preserving Reinstall

```mermaid
sequenceDiagram
  participant Panel as novus-panel
  participant Src as Source novus-agent
  participant Dst as Target novus-agent

  Panel->>Src: InspectInstanceTransferSource / ExportInstanceTransferSource
  Src-->>Panel: InstanceTransferSourceFrame stream
  Panel->>Dst: StageInstanceTransferDestination
  Panel->>Dst: PublishInstanceTransferVolume
  Panel->>Dst: PrepareInstanceTransferContainer / Activate
  Panel->>Dst: CheckInstanceTransferActivation
```

*(Все 8 флагов `NOVUS_AGENT_INSTANCE_TRANSFER_*_ENABLED` на `novus-agent` по умолчанию имеют значение `false`.)*

### 6. Самообновление агента (`UpdateAgent`)

```mermaid
sequenceDiagram
  actor Admin
  participant Panel as novus-panel
  participant GH as GitHub Releases (SGC-NOVUS/agent)
  participant Agent as novus-agent

  Admin->>Panel: Check for agent updates & trigger Update
  Panel->>GH: Fetch latest release metadata
  Panel->>Agent: gRPC NovusAgent.UpdateAgent (signed)
  Agent->>GH: Download binary + checksums.txt
  Agent->>Agent: Verify SHA-256 -> save .bak -> replace binary -> systemctl restart novus-agent
```

## Сводка по хранилищам и секретам

Точная схема файловой системы, порты, юниты systemd и границы изоляции секретов приведены в [манифесте экосистемы](ECOSYSTEM_MANIFEST.md) и [сводных матрицах](../knowledge-base/matrices.md).
