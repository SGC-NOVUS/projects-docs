---
id: panel-core-architecture-ecosystem-manifest
cluster: novus-os
category: panel-core-architecture
order: 100
status: active
version: 0.12.1-dev
title: NOVUS-OS Ecosystem Manifest
description: '**Status:** normative cross-repository architecture contract **Scope:**
  panel-core, agent-core, installer, and modules **Canonical source:** this document
  is authored in panel-c...'
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/architecture/ECOSYSTEM_MANIFEST.md
managed_by: sync_private_docs
---
# NOVUS-OS Ecosystem Manifest

**Status:** normative cross-repository architecture contract  
**Scope:** `panel-core`, `agent-core`, `installer`, and `modules`  
**Canonical source:** this document is authored in `panel-core/docs/architecture/ECOSYSTEM_MANIFEST.md` and synchronized verbatim to `panel-core/ECOSYSTEM_MANIFEST.md` and `agent-core/ECOSYSTEM_MANIFEST.md`.

## Policy: No AI Authorship References

- Repositories in this ecosystem must not contain statements that code was authored, generated, or developed by AI assistants.
- This prohibition applies to source files, documentation, manifests, release notes, and changelogs.
- During cross-repo synchronization, remove AI-authorship or AI-generation attribution strings if present.

## Policy: Documentation Language, Sanitization & Placeholders

- Author all public and repository documentation in **English** as the Single Source of Truth; localization into other languages (such as `ru` and `uk`) is generated downstream via `projects-docs`.
- Never place real production domains, IPs, tokens, private keys, or internal credentials in documentation prose or examples. Use neutral placeholders (`panel.domain.com`, `id.domain.com`, `docs.domain.com`, `node1.domain.com`, `admin@domain.com`, `security@domain.com`).
- Public documentation (`docs/` exported to `projects-docs` and ingested via `POST /api/docs` into the portal database) covers user guides, operator/admin manuals, references, runbooks, FAQs, and sanitized security architecture. Internal audits, migration plans, evidence logs, and working notes remain strictly in `docs/dev/` (excluded from public export).
- Document stubbed, preview-only, disabled-by-default, or deferred features honestly with explicit status notes.

## 1. Product Vision & Architecture Philosophy

NOVUS-OS is a Web-OS for operating managed infrastructure through one browser-native control surface. It replaces fragmented external administration tools such as WinSCP and PuTTY with permissioned product workflows: file management, terminal access, service and container lifecycle, networking, backups, websites, databases, telemetry, identity/SSO, and security administration.

The product has two complementary UI modes:

| Mode | Purpose |
| --- | --- |
| **Dashboard** | Fast operational overview: health, telemetry, alerts, queues, inventory, and high-frequency actions. |
| **WebDesktop** | A persistent, multi-tool workspace for authenticated operators, with routed views for files, terminals, instances, websites, databases, and administration. |

The frontend is a Vue 3.5 / Vite 8 / Tailwind CSS 4.3 SPA/PWA embedded directly inside the `novus-panel` Go binary (`core-go/web/dist` via `go:embed`). Identity self-service and OIDC pages are embedded inside the standalone `novus-id` Go binary (`core-go/internal/domains/novusid/web/dist`). PWA is a delivery and resilience property of the Panel UI; it never transfers host authority to the browser.

Architecture follows strict control/data/bootstrap separation:

1. The Panel (`novus-panel` + `novus-id`) decides *who may request what*, persists intent and state in PostgreSQL 18, and presents results.
2. The Agent (`novus-agent`) performs privileged, host-local work only after an authenticated transport request.
3. The Installer (`novus-installer`) prepares a host once, transfers durable ownership to Panel and Agent, then removes its own bootstrap surface.

## 2. Tripartite Boundary Matrix (+ Modules)

| Repository / role | Allowed and owned | Strictly prohibited |
| --- | --- | --- |
| **`panel-core` - Brain / Control-Plane** | Pure Go binaries (`novus-panel`, `novus-id`), embedded Vue 3/PWA UI, PostgreSQL 18 product state (`novus_os`, `novus_id`, `novus_sd`), IAM/OIM policy evaluation, REST/WebSocket/OIDC routing, background workers, audit trails, command intent, connection metadata, business rules, and presentation of Agent results. | Direct root-level host administration; direct Docker socket use; raw host filesystem mutation; local PTY ownership; embedding privileged Bash or `sudo` workflows as a replacement for Agent RPC. New code must use the Agent transport client and typed protobuf contracts. |
| **`agent-core` - Hands and feet / Data-Plane** | Long-running Go daemon (`novus-agent`), diagnostic probe (`novus-grpc-probe`), authenticated gRPC services, host probes, Docker and system operations, VFS enforcement, container filesystem operations, PTY streaming, telemetry collection, Nginx preset/conflict management, SFTP compatibility listener, and management of canonical instance volumes. | Web UI, browser session/authentication flows, product IAM/OIM policy decisions, PostgreSQL control-plane state, business workflow orchestration, or direct coupling to Panel internals and database schema. |
| **`installer` - Ephemeral bootstrapper** | Root-only preflight, dependency installation, download and verification of versioned release artifacts, initial PostgreSQL setup/migrations, `master.sealed` + internal ECDSA P-256 mTLS CA provisioning, initial admin bootstrap (`NID-0000000` / `global_admin`), local agent pre-pairing, terminal installation progress, and post-install health check. | Becoming a permanent service, acting as the Panel runtime, retaining user credentials after completion, implementing ongoing host lifecycle operations, or remaining on a successful production host. |
| **`modules` - Plugin & Contract Registry** | Module manifests (`module.json`), release archives, checksums/signatures, `registry/index.json`, `contracts/panel-agent-api.manifest.json`, module docs/locales, and packaging/validation automation. | Bypassing `platform_contract` verification, shipping unsigned production plugin releases, or embedding undocumented control-plane privileges. |

The Installer owns a temporary setup protocol only: a token-gated embedded HTTP UI, `GET /api/locales/{lang}`, `POST /api/setup`, and `GET /api/stream` for JSON status frames and raw binary PTY output. This is not a Panel-to-Agent control channel and does not grant the browser any durable host authority.

### Panel Domain Ownership

`panel-core/core-go/internal/domains/` is the Panel's active Go application boundary (24 domains): `agents`, `backups`, `branding`, `dashboard`, `databases`, `events`, `iam`, `identity`, `ims`, `instances`, `monitoring`, `networkchannels`, `nomenclature`, `novusid`, `novusidadmin`, `profile`, `runtime`, `scheduler`, `security`, `settings`, `setup`, `terminal`, `transport`, and `users`.

HTTP routes are composed in the Go server routers (`novus-panel`: 597 registrations; standalone `novus-id`: 80 registrations) and verified against `docs/api-reference/openapi_3.1.yaml` via `core-go/cmd/audit-go-openapi -strict`. The legacy PHP backend tree (`app/`, `bootstrap/`, `config/`, `routes/api.php`, `resources/views/`) was removed in commit `f68b3b8`.

### Compatibility Debt Is Not Authority

Any remaining legacy compatibility paths, fallback scripts, or pre-Go release scaffolding (`composer.json`, `artisan`, `deploy/rollback-to-php.sh`, deferred v1.1 UI routes `bots`/`loader`/`matrices`) are transitional debt, not precedent. They must not be extended for new functionality.

## 3. Inter-Process Communication Contract

Panel-to-Agent communication is gRPC-first over TLS/mTLS. The authoritative protobuf definitions live in `agent-core/proto/` (`novus.proto`, `novus_fs.proto`, `novus_runtime_surface.proto`), mirrored selectively in `panel-core/core-go/proto/`. The live Agent gRPC server registers **5 services** plus standard `grpc.health.v1.Health`: `NovusAgent` (31/31 RPCs), `InstanceService` (24/24), `BackupService` (4/4), `NovusRuntimeSurface` (78/78), and `NovusFileSystem` (1/6 implemented: `ReadFileStream` only).

| Aspect | Contract |
| --- | --- |
| Transport | TLS is mandatory for the Agent gRPC listener (`127.0.0.1:9443` by default on local installs). Mutual TLS (`NOVUS_AGENT_GRPC_CLIENT_CA`) is enforced when configured; the Agent also supports an outbound `panel_command_worker` pull/ack loop for `scheduler.task.execute`, `backup.dispatch`, and `monitoring.probe.execute`. |
| Authentication | Each privileged gRPC request carries `x-panel-uuid`, `x-request-timestamp`, and `x-signature`. The Agent validates HMAC-SHA256 over the protobuf payload followed by the timestamp, a 15-second default clock window, the Panel lock, replay protection, token-bucket rate limits (`600/min`, burst `120`), and security audit logging before executing work. Pairing and standard gRPC health are the deliberately unsigned exceptions. |
| Authorization | The Panel evaluates user IAM/OIM rights (7 seeded system roles: `viewer`, `operator`, `server_admin`, `db_manager`, `admin`, `global_admin`, `system_admin`, plus dynamic OIM policies and step-up `423`) before issuing intent. The Agent enforces only its own narrow operation/scoping boundary and never treats browser input as authorization. |
| Identity and correlation | Requests use UUIDv7 node identity and request IDs. Logs, events, errors, and state acknowledgements preserve correlation across the boundary. |
| Unary operations | Host information, container lifecycle, VFS, websites, SSL, system operations, backup operations, VM lifecycle, and telemetry queries use typed protobuf messages. Signed `ExecuteWebsiteIntent` dispatches scoped host intents without exposing raw Docker API payloads. |
| Server streams | Instance provisioning and container pull progress use typed server streams; logs, telemetry, and continuous outputs follow bounded, cancellable stream contracts. |
| Bidirectional PTY | Browser terminal traffic connects via ticket-gated `GET /ws/instances/{nid}/pty` on `novus-panel`, relayed to `novus-agent` (`NovusAgent.PtyStream` frames: `open`, `input`, `resize`, `output`, `exit`, `error` or `/api/servers/{id}/ws`). The Agent permits only configured shell paths without shell interpolation. |

Neither repository may change protobuf service names, message fields, metadata names, signing rules, or stream semantics independently. A contract change requires coordinated source, generated stubs, Panel call-sites, Agent handlers, and focused compatibility tests in the same release plan.

## 4. Storage & Filesystem Topology Standard

The canonical physical storage root for managed persistent data is:

```text
/var/lib/novus/volumes/
├── games/      # Game-server instance volumes
├── service/    # Application and service instance volumes
└── web/        # Docker website and web-container volumes
```

`/www/containers` is a navigation entry point, not a second storage tree:

```text
/www/containers -> /var/lib/novus/volumes/web
```

The remaining host boundary on a Go-stack installation is:

```text
/usr/local/bin/novus-panel              # Go control-plane binary (embedded SPA/PWA)
/usr/local/bin/novus-id                 # Go standalone OIDC IdP binary (embedded SPA)
/usr/local/bin/novus-agent              # Go data-plane daemon binary
/opt/novus-deploy/                      # Deployed SQL migrations and helper scripts
/var/lib/novus-panel/                   # Panel WorkingDirectory / StateDirectory (0700 novus:novus)
/www/sites/                             # Classic host-level sites, independently isolated
/etc/novus/secrets/                     # Secrets outside any web root (0750 root:novus)
/etc/novus/secrets/novus-panel.env      # Panel production env (0640 root:novus)
/etc/novus/secrets/novus-id.env         # IdP production env (0640 root:novus_id)
/etc/novus/secrets/master.sealed        # Hardware-bound AES-256-GCM sealed master key (0640 root:novus)
/etc/novus/secrets/module_registry_public_keys.json
/etc/novus/panel-go/node.kek            # Node credential KEK (0600 novus:novus)
/etc/novus/id-go/active.pem             # RSA-2048 OIDC signing key (0600 novus_id:novus_id)
/etc/novus/agent.yaml                   # AES-256-GCM encrypted Agent pairing state (0600)
/etc/novus/novus-agent.env              # Agent runtime environment (0600)
/etc/novus/tls/                         # Internal ECDSA P-256 mTLS CA and node/client certs
/etc/novus/manifest.json                # Durable bootstrap/host identity metadata (0600)
```

Secrets must remain outside tenant/container mounts and web roots. Agent state, TLS private keys, master keys, KEK, RSA signing keys, JWT secrets, and installer audit records are host secrets and must not be mounted into tenant containers. The Agent must resolve volume paths through its constrained VFS/instance rules and must not allow traversal between tenant roots, system binaries, or secret paths.

### Current Implementation Variances

The following are audited facts, not approvals for new code:

| Surface | Current fact | Required direction |
| --- | --- | --- |
| Agent VFS policy | Runtime bootstrap resolves the allowlist through `pkg/vfs`. The code default is `scoped_runtime` on `/var/lib/novus/volumes/{games,service,web}`. `host_admin` resolves to `/` only when `NOVUS_AGENT_VFS_POLICY_MODE=host_admin` is explicitly set. | Keep `scoped_runtime` as default and keep symlink containment tests strict. |
| `NovusFileSystem` service | `NovusFileSystem` is declared, generated, registered in `daemon_runtime.go`, and advertised in gRPC health, but implements only `ReadFileStream` (1/6 RPCs; the remaining 5 return `Unimplemented`). | Implement the remaining 5 RPCs or reconcile registration/health/Panel call sites before exposing them publicly. |
| `matrix.deploy` intent | Older proto comments claim `matrix.deploy` stays denied, whereas `ipc_policy.go` allows it on signed gRPC (`websiteIntentAllowed()`) while denying it on unsigned Unix IPC. | Keep proto comments, `docs/API.md`, and `ipc_policy.go` aligned. |
| Agent auxiliary transports | The daemon also starts HTTP/WS-console/probes (`127.0.0.1:8080`), optional HTTPS VFS upload, Unix Socket IPC (`/run/novus/agent.sock`), and SFTP-only SSH (`:2022`). | Treat them as Agent transport adapters, not a second product UI or policy layer; converge auth and scope checks with gRPC. |
| Installer artifact integrity | Release downloads check HTTP status, minimum size, and `tar -tzf` readability, but do not yet enforce SHA-256 or signature verification. | Verify release `checksums.txt` / signatures before activating downloaded artifacts. |
| Installer preflight & TLS | Runtime preflight checks ports `80` and `443` only (not `8080`/`9443`/`18086`/`18087`/`5432`) and still checks `mysqldump`. Certbot requests `<domain>` only without `id.<domain>` SAN while the generated `id.<domain>` vhost reuses `<domain>`'s certificate. | Check all required ports, drop legacy `mysqldump`, and include `id.<domain>` in TLS issuance. |
| Installer session transport | The temporary setup server binds `:8080` over plain HTTP with a 128-bit reusable URL token and an `HttpOnly`/`SameSite=Strict` cookie without `Secure`. | Recommend SSH port-forwarding (`--listen 127.0.0.1:8080`) and implement transport/cookie hardening. |
| Installer step 16 & TPM2 | Conditional tasks for Restore, Security Entrance, Integrations, and Cloudflare KMS still call a removed PHP bootstrap helper (`legacy_php_bootstrap_removed`); TPM2 sealing has no implementation. | Implement Go-native equivalents or remove/disable UI selectors cleanly. |
| Deferred v1.1 Panel modules | `bots`, `loader`, and `matrices` are omitted from `AppShell.vue` navigation and blocked in Go (`audit-go-openapi`), though UI routes/files still exist. | Clearly mark as deferred until Go API contracts are shipped. |
| `modules` manifest/registry drift | Dirty working trees dropped `platform_contract` on 7 modules; versions diverge across disk, `registry/index.json`, `CHANGELOG.md`, and module `README.md`; `ims` and `monitoring` collide on `sidebar.order: 2`. | Reconcile manifests, rebuild signed `registry/index.json`, and enforce CI gates. |

## 5. Autonomous System Engine & Engineering Invariants

All engineering work must preserve the repository-local subsystem boundaries and the following invariants.

### When Working in `panel-core`

- Implement product policy, persistence, IAM/OIM, API contracts, services, embedded UI, background workers, and orchestration only in Go (`core-go/`) and Vue (`resources/`).
- Do not add shell execution, `sudo`, Docker socket access, root commands, direct host VFS mutation, or long-lived PTY ownership inside Panel handlers.
- Express host intent through the Agent gRPC transport boundary; preserve OpenAPI/AsyncAPI contracts (`core-go/cmd/audit-go-openapi -strict`).
- Treat agent response data as untrusted transport input until validated and mapped to Panel domain objects.

### When Working in `agent-core`

- Implement typed gRPC handlers, signed-request validation, replay defense, host-local execution, VFS containment, telemetry, and PTY stream handling.
- Do not add a Web UI, browser authentication/session implementation, Panel database access, or business/IAM policy engine.
- Do not widen privileges or filesystem roots merely to satisfy a Panel convenience request; evolve the typed contract and validation together.

### When Working in `installer`

- Implement only repeatable preflight/bootstrap steps, release acquisition and validation, initial configuration, installation telemetry, and final health verification.
- Keep every side effect idempotent and make `--dry-run` side-effect-free.
- Download compiled/versioned release artifacts from approved distribution sources; do not compile or become the production control plane.
- In non-development, non-dry-run success paths, resolve the current executable with `os.Executable()` and remove it after emitting the final completion event.

### Cross-Repository Rules

- Do not duplicate another repository's authority to avoid an RPC or deployment change.
- Do not expose secrets, private keys, raw credentials, real production domains, or host-level secret paths in browser payloads, logs, telemetry, or public documentation.
- Keep migrations and install/configuration steps idempotent.
- Changes crossing a boundary must update the relevant contract, documentation, focused tests, and release sequencing together.
- A functional/code change is not complete until both the repository `CHANGELOG.md` and the relevant documentation are updated in the same change set.
- Enterprise docs acceptance gate for each changed feature:
  - UI coverage: forms, fields, buttons, states, validation, and operator-visible errors.
  - API coverage: request/response contracts, constraints, limits, and compatibility notes.
  - Traceability: each doc update maps to concrete implementation artifacts (module/service/handler/contract).
