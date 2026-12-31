---
id: panel-core-architecture
cluster: novus-os
category: panel-core-panel-core-architecture
order: 10
status: active
version: 0.12.1-dev
title: NOVUS-OS System Architecture
description: Complete Go control-plane architecture (novus-panel, novus-id, novus-agent,
  PostgreSQL 18, Nginx) with sequence diagrams for auth, gRPC, PTY, VFS, backups,
  transfers, and updates.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/architecture/ARCHITECTURE.md
managed_by: sync_private_docs
---
# NOVUS-OS System Architecture

NOVUS-OS follows a strict separation between **control plane** (`novus-panel` + `novus-id`), **data plane** (`novus-agent`), and **ephemeral bootstrap** (`novus-installer`).

## System Topology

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

## Control-Plane Binaries (`core-go/cmd/`)

| Binary | Default Addr | Embedded Frontend | Purpose |
| --- | --- | --- | --- |
| `novus-panel` | `:8081` (dev), `127.0.0.1:18080` (template), `127.0.0.1:18087` (installer) | `core-go/web/dist` (Vue 3.5 / PWA) | 597 HTTP/WS routes across 24 domains, 14–16 background workers, Agent gRPC client, admin CLI |
| `novus-id` | `127.0.0.1:18086` (loopback mandatory) | `core-go/internal/domains/novusid/web/dist` + compiled email templates | 80 OIDC/account routes, RS256 + PKCE S256, Passkeys, TOTP, self-service OAuth2 apps |
| `audit-go-openapi` | CLI | — | Strict parity check between Go route registrations and `openapi_3.1.yaml` |
| `novus-import-mounts` | CLI | — | Utility to import storage mount definitions |

## The 24 Go Domains (`core-go/internal/domains/`)

| Domain | Route Count (`novus-panel`) | Primary Responsibilities |
| --- | ---: | --- |
| `runtime` | 259 | Websites, instances, VFS, nodes, dashboard, agents, Steam, sites, client, integrations, backup-plans, container-fs, webhooks, registry, branding, profile, mounts, modules, maps, file-gateways, terminal, backups, monitoring, ref-options, maintenance, IMS, events |
| `security` | 44 | Local/panel login, TOTP MFA, WebAuthn Passkeys, API keys, social auth, OIDC SSO |
| `instances` | 33 | Container lifecycle, preserving reinstall, cross-node transfer, power schedules, PTY tickets |
| `backups` | 33 | Backup plans, runs, retention purge, restore drills, downloads |
| `transport` | 25 | Agent transport endpoints (`/api/agent/*`, `/api/control/*`), command pull/ACK |
| `novusidadmin` | 25 | `/api/novusid/admin/*` (19) + `/api/sso/*` (6), external OIDC & one-click TLS/Nginx |
| `users` | 20 | User directory, invitations, status, roles |
| `monitoring` | 19 | Probes, alerts, status feeds, WAN usage |
| `databases` | 19 | PostgreSQL/MariaDB management, exports, `restore/copy` |
| `profile` | 18 | Profile settings, avatars, linked identities |
| `iam` | 16 | Roles, permissions, dynamic OIM policy groups, step-up checks |
| `setup` | 15 | First-run setup status & reference endpoints |
| `scheduler` | 14 | Automatic task scheduling & dispatch |
| `nomenclature` | 11 | Canonical IDs (`NID`, `NGP`, `NOD`) and counters |
| `networkchannels` | 11 | Network channels, aliases, port allocation |
| `ims` | 11 | Incident Management System / Service Desk backend & archiver |
| `settings` | 7 | Platform settings (`panel_settings`, hot-reloadable `sso_external`) |
| `branding` | 7 | Theme, panel name, logo, title template |
| `agents` | 4 | Agent registration, healthchecks, release checks |
| `dashboard` | 3 | Overview widgets & summaries |
| `terminal` | 2 | Terminal ticket/session coordination |
| `identity`, `events`, `novusid` | *(shared / 80 on `novus-id`)* | Identity primitives, event bus, standalone OIDC IdP |

*(Plus `1` `/api/health` route = **597** registrations in `novus-panel` + **80** in `novus-id` = **677** total.)*

## Key Interaction Sequences

### 1. Authentication & SSO (`novus-panel` ↔ `novus-id` / External OIDC)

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

### 2. Ticket-Gated Browser PTY Terminal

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

### 3. Direct VFS Stream Upload (Dedicated HTTPS Listener)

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

### 4. Automated Backup & Restore Drill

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

### 5. Cross-Node Transfer & Preserving Reinstall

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

*(All 8 `NOVUS_AGENT_INSTANCE_TRANSFER_*_ENABLED` flags default to `false` on `novus-agent`.)*

### 6. Agent Self-Update (`UpdateAgent`)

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

## Storage & Secrets Summary

See [Ecosystem Manifest](ECOSYSTEM_MANIFEST.md) and [Consolidated Matrices](../knowledge-base/matrices.md) for the exact filesystem layout, ports, systemd units, and secret-isolation boundaries.
