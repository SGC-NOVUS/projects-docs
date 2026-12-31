---
id: panel-core-env-vars
cluster: novus-os
category: panel-core-panel-core-reference
order: 20
status: active
version: 0.12.1-dev
title: Environment Variables Reference
description: Complete catalog of environment variables read by novus-panel and novus-id
  Go binaries, grouped by subsystem.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/reference/environment-variables.md
managed_by: sync_private_docs
---
# Environment Variables Reference

Verified directly against `core-go/` source (test-only `*_TEST_*` variables omitted). Production values live in `/etc/novus/secrets/novus-panel.env` (`0640 root:novus`) and `/etc/novus/secrets/novus-id.env` (`0640 root:novus_id`).

> **Note:** Set `NOVUS_PANEL_ENV_FILE=/dev/null` in systemd units so `novus-panel` relies exclusively on systemd `EnvironmentFile=` rather than reading a `.env` file on disk.

## 1. Core HTTP, TLS & Master Key (`novus-panel`)

| Variable | Notes / Typical Value |
| --- | --- |
| `NOVUS_PANEL_HTTP_ADDR` | `:8081` (dev default), `127.0.0.1:18080` (env template), `127.0.0.1:18087` (`novus-installer`) |
| `NOVUS_PANEL_TRUSTED_PROXY_IP` | Reverse-proxy IP trusted for client IP headers (`127.0.0.1`) |
| `NOVUS_PANEL_ENV_FILE` | Optional env file override (`/dev/null` in systemd) |
| `NOVUS_PANEL_TLS_CERT` / `NOVUS_PANEL_TLS_KEY` | Optional direct TLS termination |
| `NOVUS_PANEL_UUID` | Panel UUIDv7 identity locked with paired agents |
| `NOVUS_PANEL_GO_RELEASE_REPOSITORY` | GitHub repo checked for updates (default `SGC-NOVUS/panel` / `agent`) |
| `NOVUS_MASTER_KEY_HYBRID_SEALED_PATH` | Path to `master.sealed` (delivered via `LoadCredential=` in systemd) |
| `NOVUS_MASTER_KEK_B64` / `NOVUS_MASTER_KEY_KEK_B64` | Base64 KEK override for master key operations |
| `NOVUS_NODE_SECRET_KEK_FILE` | Path to `node.kek` (`/etc/novus/panel-go/node.kek`, `0600 novus:novus`) |
| `NOVUS_PANEL_ADMIN_USER` / `NOVUS_PANEL_ADMIN_PASS` | Optional bootstrap/test overrides |

## 2. Databases (PostgreSQL 18 + Optional Data-Plane)

| Variable | Notes |
| --- | --- |
| `NOVUS_POSTGRES_DSN` | Primary `novus_os` PostgreSQL 18 DSN |
| `NOVUS_ID_POSTGRES_DSN` | Identity `novus_id` PostgreSQL 18 DSN |
| `NOVUS_MOUNT_IMPORT_POSTGRES_DSN` | Used by `cmd/novus-import-mounts` |
| `OS_DB_HOST`, `OS_DB_PORT`, `OS_DB_DATABASE`, `OS_DB_USERNAME`, `OS_DB_PASS_FILE` | Discrete `novus_os` connection components |
| `ID_DB_HOST`, `ID_DB_PORT`, `ID_DB_DATABASE`, `ID_DB_USERNAME`, `ID_DB_PASS_FILE` | Discrete `novus_id` connection components |
| `PAYLOAD_DB_HOST`, `PAYLOAD_DB_PORT`, `PAYLOAD_DB_DATABASE`, `PAYLOAD_DB_USERNAME`, `PAYLOAD_DB_PASS_FILE` | **Optional** customer data-plane DB (e.g., MariaDB) for PG-only installs |

## 3. Authentication, JWT, PTY & External SSO (`novus-panel`)

| Variable | Notes |
| --- | --- |
| `NOVUS_PANEL_JWT_SECRET` | Signing secret for Panel JWTs |
| `NOVUS_PANEL_JWT_ISSUER` / `NOVUS_PANEL_JWT_AUDIENCE` | JWT issuer/audience claims |
| `NOVUS_PTY_TICKET_SECRET` | Secret signing single-use `/ws/instances/{nid}/pty` tickets |
| `NOVUS_PTY_ALLOWED_ORIGINS` | Comma-separated allowed WebSocket browser origins |
| `NOVUS_SSO_ISSUER` | External OIDC issuer URL (e.g., `https://id.domain.com`) — also configurable dynamically in `panel_settings` (`sso_external`, hot-reloaded) |
| `NOVUS_SSO_ISSUER_LOOPBACK` | Optional local loopback URL for server-side discovery/token exchange |
| `NOVUS_SSO_CLIENT_ID` | OIDC client ID |
| `NOVUS_SSO_CLIENT_SECRET_FILE` | File containing OIDC client secret |
| `NOVUS_SSO_ORIGIN` | Public origin for redirect URI construction (`https://panel.domain.com`) |
| `NOVUS_SSO_ONLY` | When enabled, forces SSO login (DB-backed `enforce_panel_login` also controls this; `?local=1` provides local emergency login) |
| `NOVUS_LICENSE_ENFORCEMENT` | `off` (default) or `on` |
| `NOVUS_LICENSE_PUBLIC_KEY_B64` | Ed25519 public key for license verification |
| `NOVUS_PANEL_LICENSE_TOKEN_FILE` | Path to license token file |

## 4. Agent Transport, Upload & Workers

| Variable | Notes |
| --- | --- |
| `NOVUS_LOCAL_AGENT_ID` | UUIDv7 of the co-located `novus-agent` |
| `NOVUS_AGENT_GRPC_ENDPOINT` | Default local endpoint (`127.0.0.1:9443`) |
| `NOVUS_AGENT_TLS_CA` / `NOVUS_AGENT_TLS_SERVER_NAME` | Trust CA and TLS SNI (`localhost`) for agent gRPC |
| `NOVUS_AGENT_SHARED_SECRET` *(fallback `AGENT_SHARED_SECRET`)* | HMAC shared secret |
| `NOVUS_AGENT_INGRESS_SIGNING_SECRET` | Optional dedicated secret for SFTP ingress auth |
| `NOVUS_AGENT_TOKEN_ISSUER` / `NOVUS_AGENT_TOKEN_AUDIENCE` | Agent token issuer/audience |
| `NOVUS_AGENT_UPLOAD_HTTPS_URL` | Browser-facing dedicated agent upload endpoint |
| `NOVUS_PANEL_UPLOAD_AGENT_ID` | Exact registered agent ID handling direct browser uploads |
| `NOVUS_INSTANCE_TRANSFER_PREPARATION_ENABLED` | Starts `transfer_preparation_worker` when `true` |
| `NOVUS_INSTANCE_TRANSFER_ACTIVATION_ENABLED` | Enables transfer activation phase |
| `NOVUS_INSTANCE_TRANSFER_BRIDGE_ENABLED` | Enables transfer bridge transport |
| `NOVUS_INSTANCE_TRANSFER_RETURN_ENABLED` | Enables return-transfer orchestration |
| `NOVUS_NETWORK_CYCLE_AGENT_IDS` | Comma-separated agent IDs enabling periodic `runNetworkCycles` worker |
| `NOVUS_TRANSPORT_SEED_AGENT_ID`, `NOVUS_TRANSPORT_SEED_COMMAND_ID`, `NOVUS_TRANSPORT_SEED_COMMAND_TYPE`, `NOVUS_TRANSPORT_SEED_SCHEDULER_CONTRACT_VERSION`, `NOVUS_TRANSPORT_SEED_SUPPORTED_COMMANDS` | Optional transport seeding controls |

## 5. Backups, IMS, Integrations & Websites

| Variable | Notes |
| --- | --- |
| `BACKUPS_GLOBAL_RETENTION_DAYS` | Default retention window for backup purge worker |
| `NOVUS_BACKUP_DOWNLOAD_SIGNING_KEY` | Signing key for time-limited backup download URLs |
| `NOVUS_BACKUP_STORAGE_PROVIDER` / `NOVUS_BACKUP_STORAGE_BUCKET` | Remote backup storage configuration |
| `NOVUS_SD_ARCHIVE_MONTHS` | Retention before `sd_archiver` archives IMS records |
| `CLOUDFLARE_API_TOKEN` | Cloudflare DNS integration |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `NOVUS_TELEGRAM_CALLBACK_TOKEN` | Notification / callback integration |
| `GEMINI_API_KEY`, `GEMINI_MODEL` | Optional AI provider config |
| `OPENAI_API_KEY`, `OPENAI_BASE_URL`, `OPENAI_MODEL` | Optional OpenAI-compatible provider config |
| `NOVUS_WEBSITE_PHP_VERSION`, `NOVUS_WEBSITE_PHP_EXTENSIONS` | Defaults for hosted classic PHP sites |
| `NOVUS_PHP_INI_MEMORY_LIMIT`, `NOVUS_PHP_INI_UPLOAD_MAX_FILESIZE`, `NOVUS_PHP_INI_MAX_EXECUTION_TIME` | Default PHP INI values passed via agent intents |

## 6. Standalone Identity Provider (`novus-id`)

| Variable | Notes |
| --- | --- |
| `NOVUS_ID_HTTP_ADDR` | Must be loopback `ip:port` (default `127.0.0.1:18086`) |
| `NOVUS_ID_POSTGRES_DSN` | Required; must target database `novus_id` |
| `NOVUS_ID_ISSUER` | Public OIDC issuer URL (e.g., `https://id.domain.com`) |
| `NOVUS_ID_SIGNER_FILE` | RSA-2048 PKCS#8 private key (`/etc/novus/id-go/active.pem`, `0600 novus_id:novus_id`) |
| `NOVUS_ID_PORTAL_URL` | Account portal redirect URL (e.g., `https://id.domain.com/account`) |
| `NOVUS_ID_PUBLIC_SITE` | Redirect target for `GET /` on `novus-id` (override to avoid hardcoded project default) |
| `NOVUS_ID_PUBLIC_SITE_URL` | Public site origin URL |
| `NOVUS_ID_PASSKEY_ORIGIN` | Allowed WebAuthn RP origin |
| `NOVUS_ID_REGISTRATION_ENABLED` | Enables/disables `/register` self-signup |
| `NOVUS_ID_LEGACY_TOTP_SECRET_FILE` | Used by `import-panel-totp` |
| `NOVUS_ID_RETIRED_JWKS_FILE` / `NOVUS_ID_RETIRED_PUBLIC_KEYS` | Former RSA public keys kept in `jwks.json` during signing key rotation |
