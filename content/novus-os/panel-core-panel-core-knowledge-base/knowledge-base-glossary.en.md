---
id: knowledge-base-glossary
cluster: novus-os
category: panel-core-panel-core-knowledge-base
order: 10
status: active
version: 0.12.1-dev
title: Glossary (A–Z)
description: Comprehensive alphabetical A-Z glossary of NOVUS-OS identifiers, cryptographic
  artifacts, runtime modes, cookies, protocols, roles, and Go/Vue internals.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/knowledge-base/glossary.md
managed_by: sync_private_docs
---
# Glossary (A–Z)

Every entry maps directly to verified source code across `panel-core`, `agent-core`, `installer`, and `modules`.

## A
- **`__Host-novus-session`** — `HttpOnly`, `Secure` cookie set by `novus-panel` for authenticated browser sessions (replaces legacy PHP `sgc_sso`).
- **`__Host-novus_id_session`** — `HttpOnly`, `Secure` cookie set by standalone `novus-id` for the Account Portal (`https://id.domain.com/account`).
- **`active.pem`** — RSA-2048 PKCS#8 private key (`/etc/novus/id-go/active.pem`, `0600 novus_id:novus_id`) signing OIDC tokens (`RS256`).
- **`AgentUUID`** — RFC 9562 UUIDv7 uniquely identifying a `novus-agent` instance inside `agent.yaml` and `panel_nodes`.
- **`agent.yaml`** — AES-256-GCM encrypted pairing envelope (`/etc/novus/agent.yaml`, `0600`) storing pairing state, `panel_uuid` lock, HMAC master secret, and hashed one-time pairing tokens. Not a daemon config file.
- **`allowedPanelModules`** — Go permission-to-sidebar map in `core-go/internal/domains/security/delivery/http/handlers.go` computing visible modules for `/api/auth/permissions-manifest` (includes `terminal` for `platform.terminal.access` and `instance.console`).

## B
- **`backup.dispatch.durable.v1`** — Capability advertised by `novus-agent`'s outbound `panel_command_worker` for durable backup execution.

## C
- **Conflict Guard (`conflicts.go`)** — Validation pass added in `agent-core` `v0.8.1-dev` rejecting duplicate `server_name`, duplicate `default_server`, and colliding `limit_req_zone` directives before applying Nginx configs.

## D
- **Data-Plane (`agent-core`)** — Privileged host-local Go daemon executing signed operations with no browser UI, Panel DB, or IAM policy engine.
- **`db_manager`** — Seeded database-scoped role (inherits `viewer`; **starts with zero direct `role_permissions` grants** in `0014`/`0042` — assign explicitly).
- **DEK / KEK** — Data Encryption Key / Key Encryption Key pattern protecting `node.kek` and `master.sealed`.

## E
- **`enforce_panel_login`** — Dynamic `panel_settings` toggle (`a8d7e8e`) redirecting unauthenticated panel requests to SSO. Bypass for break-glass recovery via `/login?local=1`.
- **`ExecuteWebsiteIntent`** — Signed gRPC RPC on `NovusAgent` dispatching 167 distinct scoped host intents (`vhost.*`, `ssl.*`, `php.*`, `database.*`, `backup.*`, `firewall.*`, `fail2ban.*`, `storage.*`, `supervisor.*`, `matrix.deploy`, etc.).

## F
- **Federation Dispatch** — Signed RPC family (`RuntimePlacementFederationDispatch*`) coordinating workload placement across multiple paired nodes.

## G
- **`global_admin`** — Seeded global administrative role (inherits `admin`). Assigned to `NID-0000000` by `novus-installer` `v0.2.4-dev+` so bootstrap password login works without a pre-enrolled Passkey.

## H
- **`host_admin` (VFS Mode)** — Explicit opt-in `NOVUS_AGENT_VFS_POLICY_MODE=host_admin` widening VFS roots to `/` (logs startup warning). Normal workloads use `scoped_runtime`.
- **HMAC-SHA256 Signing** — Request authentication header (`x-signature`) computed over raw protobuf payload (or HTTP probe JSON body) concatenated with `x-request-timestamp`.

## I
- **IAM / OIM** — Identity and Access Management / Operational Identity Management (`core-go/internal/domains/iam`), enforcing static roles, 53 seeded permissions, dynamic IP allowlists, VFS access rules, and step-up MFA.
- **IMS** — Incident Management System (`core-go/internal/domains/ims`, DB `novus_sd`, UI `/service-desk`), also hosting `POST /api/ims/service-desk/archive`.
- **Instance** — Managed Docker container workload (`game`, `service`, or `web`) with persistent volume under `/var/lib/novus/volumes/{games,service,web}`.
- **`is_trusted = false`** — SQL `CHECK` constraint on user-owned OAuth2 apps (`0082`) forcing an explicit OAuth consent prompt.

## J
- **JWKS (`jwks.json`)** — JSON Web Key Set at `https://id.domain.com/.well-known/jwks.json`, supporting zero-downtime rotation via `NOVUS_ID_RETIRED_JWKS_FILE` / `NOVUS_ID_RETIRED_PUBLIC_KEYS`.

## M
- **`master.sealed`** — Hardware-bound AES-256-GCM sealed 32-byte control-plane master key (`/etc/novus/secrets/master.sealed`, `0640 root:novus`), delivered via systemd `LoadCredential=`.
- **Matrix** — Declarative server configuration template (`SGC-NOVUS/matrices`). Intent `matrix.deploy` works on signed gRPC; UI Matrices Editor is deferred v1.1.
- **mTLS (Mutual TLS)** — TLS 1.3 authentication verifying both `novus-agent` and `novus-panel` X.509 certificates (`NOVUS_AGENT_GRPC_CLIENT_CA`).

## N
- **`NGP` / `NOD` / `SVC` / `WEB` / `GRP` / `TRX` / `TCK` / `MSG` / `AUD` / `MTX` / `DOC` / `SES`** — Monotonic public nomenclature prefixes (`novus_id.nomenclature_sequences` + `nomenclature_counters`, `0015`–`0018`).
- **`NID` / `NID-0000000`** — Canonical NOVUS-ID user identifier. `novus-installer` `v0.2.4-dev+` reserves `NID-0000000` for the initial `global_admin` account.
- **`nid_app_` / `nsec_`** — Generated prefixes for self-service owned OAuth2 apps (`0082`): `nid_app_` + 24 hex chars (client ID), `nsec_` + 48 hex chars (client secret, shown once, stored as bcrypt cost 10).
- **`node.kek`** — 32-byte base64 Key Encryption Key (`/etc/novus/panel-go/node.kek`, `0600 novus:novus`) encrypting node gRPC secrets in `novus_os`.
- **`novus-id`** — Standalone Go OIDC/OAuth 2.0 identity provider (`127.0.0.1:18086`, DB `novus_id`, code `2m`, access `5m`, refresh `24h`).
- **`NOVUS_HYBRID_AUTO_UNSEAL_V1`** — Sealing envelope binding `master.sealed` to `SHA-256(machine_id + primary_mac)`.
- **`npair_<uuidv7>_<b64>`** — One-time node pairing token emitted by `novus-agent generate-pairing-token`; only its SHA-256 hash is stored in `agent.yaml`.

## O
- **`operator`** — Seeded global role (inherits `viewer`) for daily operational management of instances, websites, backups, files, monitoring, and incidents.

## P
- **`panel_command_worker`** — Outbound worker inside `novus-agent` pulling and acknowledging `scheduler.task.execute`, `backup.dispatch`, and `monitoring.probe.execute`.
- **`panel_nodes`** — PostgreSQL table in `novus_os` storing registered agent nodes and KEK-sealed gRPC secrets.
- **`PanelUUID`** — UUIDv7 identifying a `novus-panel` instance locked inside paired agents' `agent.yaml`.
- **PKCE (`S256`)** — Proof Key for Code Exchange enforced for OAuth 2.0 / OIDC authorization flows.
- **Preserving Reinstall** — Rebuilding a container runtime while preserving persistent user volumes via durable receipts (`reinstall-receipts`).

## R
- **Rclone Crypt (Zero-Knowledge)** — Client-side AES-256-GCM encrypted backup storage backend configured via `backups-storage-wizard` (keep recovery key offline).
- **`reconciling`** — Transitional state when an instance progresses through preserving reinstall or cross-node transfer stages.
- **`ReplayGuard`** — In-memory defense in `agent-core` rejecting duplicate HMAC signatures within `NOVUS_AGENT_ALLOWED_CLOCK_SKEW_SECONDS` (`15s`).
- **Restore Drill** — Automated backup integrity verification (`restore_drill_worker` / `GoRestoreDrill.vue`) restoring into an isolated target and cleaning up.

## S
- **`scoped_runtime` (VFS Mode)** — Default `novus-agent` filesystem containment restricting access to `/var/lib/novus/volumes/{games,service,web}` with symlink-escape prevention.
- **`sd_notify`** — Systemd readiness (`READY=1`) and watchdog (`WATCHDOG=1`) protocol implemented in `agent-core` (`Type=notify`, `WatchdogSec=30`).
- **`SECURITY DEFINER`** — PostgreSQL function attribute executing with owner privileges and locked `search_path` (`0062`, `0069`, `0082`).
- **`server_admin`** — Seeded server-scoped role (inherits `operator`) restricted to assigned servers.
- **`softCleanup`** — Non-destructive rollback routine in `novus-installer` removing Go binaries/configs without dropping databases or system packages.
- **`sso_external`** — Category in `panel_settings` storing dynamic External OIDC configuration with hot-reload (`628aa8d`).
- **Step-Up (`423 step_up_required`)** — Fresh 6-digit TOTP MFA verification gate before sensitive operations.
- **`stepUpModules`** — Field in `/api/auth/permissions-manifest` driving sidebar lock dialogs (`dashboard`, `databases`).
- **`system_admin`** — Highest seeded global role (inherits `global_admin`). Strictly requires a pre-enrolled WebAuthn Passkey (`identity_mfa_unavailable` otherwise).

## U
- **UUIDv7** — Time-ordered RFC 9562 identifier used as internal primary key across NOVUS-OS.

## V
- **VFS** — Virtual File System abstraction (`pkg/vfs` on `agent-core`, `/files` UI on `panel-core`).
- **`vfs_access_rules`** — PostgreSQL table (`0014`) defining per-user/per-role `ro`/`rw` path prefix limits per node (`*` or UUIDv7).
- **`viewer`** — Base read-only global role.

## W
- **WAN Billing Cycle** — Periodic interface traffic accounting collected by `agent-core/internal/modules/network` and synchronized by `runNetworkCycles` (configured via `NodeNetworkQuotaModal.vue`).
