---
id: panel-core-architecture
cluster: novus-os
category: panel-core-panel-core-architecture
order: 10
status: active
version: 0.12.1-dev
title: Системна архітектура NOVUS-OS
description: Повна архітектура Go Control-Plane (novus-panel, novus-id, novus-agent,
  PostgreSQL 18, Nginx) із діаграмами послідовностей для автентифікації, gRPC,
  PTY, VFS, резервного копіювання, перенесення та оновлень.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/architecture/ARCHITECTURE.md
managed_by: sync_private_docs
---
# Системна архітектура NOVUS-OS

NOVUS-OS дотримується суворого розділення між **Control-Plane** (`novus-panel` + `novus-id`), **Data-Plane** (`novus-agent`) та тимчасовим компонентом початкового завантаження (`novus-installer`).

## Топологія системи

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

## Бінарні файли Control-Plane (`core-go/cmd/`)

| Бінарний файл | Адреса за замовчуванням | Вбудований фронтенд | Призначення |
| --- | --- | --- | --- |
| `novus-panel` | `:8081` (dev), `127.0.0.1:18080` (шаблон), `127.0.0.1:18087` (установник) | `core-go/web/dist` (Vue 3.5 / PWA) | 597 маршрутів HTTP/WS у 24 доменах, 14–16 фонових воркерів, gRPC-клієнт агента, адміністративний CLI |
| `novus-id` | `127.0.0.1:18086` (loopback обов'язковий) | `core-go/internal/domains/novusid/web/dist` + скомпільовані шаблони листів | 80 маршрутів OIDC/акаунтів, RS256 + PKCE S256, Passkeys, TOTP, самостійні застосунки OAuth2 |
| `audit-go-openapi` | CLI | — | Сувора перевірка паритету між реєстраціями маршрутів Go та `openapi_3.1.yaml` |
| `novus-import-mounts` | CLI | — | Утиліта для імпорту визначень точок монтування сховищ |

## 24 домени Go (`core-go/internal/domains/`)

| Домен | Кількість маршрутів (`novus-panel`) | Основні обов'язки |
| --- | ---: | --- |
| `runtime` | 259 | Сайти, екземпляри, VFS, вузли, дашборд, агенти, Steam, хост-сайти, клієнт, інтеграції, плани резервного копіювання, container-fs, вебхуки, реєстр, брендинг, профіль, монтування, модулі, карти, файлові шлюзи, термінал, резервні копії, моніторинг, довідкові опції, обслуговування, IMS, події |
| `security` | 44 | Локальний/панельний вхід, TOTP MFA, WebAuthn Passkeys, API-ключі, вхід через соцмережі, OIDC SSO |
| `instances` | 33 | Життєвий цикл контейнерів, Preserving Reinstall, міжвузлове перенесення, розклади живлення, квитки PTY |
| `backups` | 33 | Плани резервного копіювання, запуски, очищення за терміном зберігання, Restore Drill, завантаження |
| `transport` | 25 | Кінцеві точки транспорту агента (`/api/agent/*`, `/api/control/*`), отримання/підтвердження команд |
| `novusidadmin` | 25 | `/api/novusid/admin/*` (19) + `/api/sso/*` (6), зовнішній OIDC та налаштування TLS/Nginx в один клік |
| `users` | 20 | Каталог користувачів, запрошення, статуси, ролі |
| `monitoring` | 19 | Проби, сповіщення, стрічки статусу, використання WAN |
| `databases` | 19 | Керування PostgreSQL/MariaDB, експорт, `restore/copy` |
| `profile` | 18 | Налаштування профілю, аватари, пов'язані облікові записи |
| `iam` | 16 | Ролі, дозволи, динамічні групи політик OIM, перевірки step-up |
| `setup` | 15 | Статус початкового налаштування та довідкові кінцеві точки |
| `scheduler` | 14 | Автоматичне планування та диспетчеризація задач |
| `nomenclature` | 11 | Канонічні ідентифікатори (`NID`, `NGP`, `NOD`) та лічильники |
| `networkchannels` | 11 | Мережеві канали, псевдоніми, виділення портів |
| `ims` | 11 | Серверна частина та архіватор системи керування інцидентами / Service Desk |
| `settings` | 7 | Налаштування платформи (`panel_settings`, перезавантажуваний без рестарту `sso_external`) |
| `branding` | 7 | Тема, назва панелі, логотип, шаблон заголовка |
| `agents` | 4 | Реєстрація агентів, перевірки працездатності, перевірки релізів |
| `dashboard` | 3 | Оглядові віджети та зведення |
| `terminal` | 2 | Координація квитків і сесій термінала |
| `identity`, `events`, `novusid` | *(спільні / 80 на `novus-id`)* | Примітиви ідентифікації, шина подій, автономний OIDC IdP |

*(Плюс `1` маршрут `/api/health` = **597** реєстрацій у `novus-panel` + **80** у `novus-id` = **677** усього.)*

## Ключові послідовності взаємодії

### 1. Автентифікація та SSO (`novus-panel` ↔ `novus-id` / зовнішній OIDC)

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

### 2. Браузерний PTY-термінал за квитком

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

### 3. Пряме потокове завантаження VFS (виділений HTTPS-слухач)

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

### 4. Автоматичне резервне копіювання та Restore Drill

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

### 5. Міжвузлове перенесення та Preserving Reinstall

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

*(Усі 8 прапорців `NOVUS_AGENT_INSTANCE_TRANSFER_*_ENABLED` на `novus-agent` за замовчуванням мають значення `false`.)*

### 6. Самооновлення агента (`UpdateAgent`)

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

## Зведення щодо сховищ і секретів

Точну схему файлової системи, порти, юніти systemd і межі ізоляції секретів наведено в [маніфесті екосистеми](ECOSYSTEM_MANIFEST.md) та [зведених матрицях](../knowledge-base/matrices.md).
