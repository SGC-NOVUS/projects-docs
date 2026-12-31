---
id: panel-core-data-protection
cluster: novus-os
category: panel-core-panel-core-security
order: 20
status: active
version: 0.12.1-dev
title: Identity & Data Protection
description: How NOVUS-OS protects credentials, identity records, node secrets, OAuth2
  tokens, and backups in the Go runtime (PostgreSQL 18).
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/security/db_id_data_protection.md
managed_by: sync_private_docs
---
# Identity & Data Protection

This guide documents how data is isolated, encrypted, and accessed across `novus-panel`, `novus-id`, and PostgreSQL 18 (replacing the pre-Go PHP service references).

## Data Classification & Isolation

| Plane / Database | Contents | Encryption & Access Control |
| --- | --- | --- |
| **`novus_id`** | Accounts (`NID-*`), bcrypt password hashes, TOTP secrets, Passkey credentials, OAuth2 clients, tokens, sessions | Least-privilege `novus_id` role; `oauth_clients` SELECT-only with `SECURITY DEFINER` RPCs (`0082`); RSA-2048 RS256 token signing (`active.pem`) with retired JWKS rotation |
| **`novus_os`** | Nodes, sealed gRPC credentials, settings (`panel_settings`), instances, backups, OIM/IAM policies | Node credentials sealed with `node.kek`; control-plane master key sealed with `master.sealed` (`NOVUS_HYBRID_AUTO_UNSEAL_V1`, AES-256-GCM) |
| **`novus_sd`** | IMS incidents and archived tickets | Isolated database; aged records archived automatically by `sd_archiver` (`NOVUS_SD_ARCHIVE_MONTHS`) |
| **Customer MariaDB (`PAYLOAD_DB_*`, optional)** | User-created website/app databases | Strictly separated from control-plane databases; no cross-database SQL joins |
| **Host Volumes** | `/var/lib/novus/volumes/{games,service,web}` | Scoped through `novus-agent` (`scoped_runtime` + symlink escape checks); no host secrets mounted into containers |

## Key Management Practices

- **Password storage:** `bcrypt` hashing with constant-time comparison and dummy-hash verification for nonexistent users.
- **Session & ticket protection:** `__Host-novus-session` cookies (`HttpOnly`, `Secure`), single-use `NOVUS_PTY_TICKET_SECRET` tickets, and scoped Bearer API keys.
- **Signing key rotation (`novus-id`):** Keep previous RSA public keys in `NOVUS_ID_RETIRED_JWKS_FILE` / `NOVUS_ID_RETIRED_PUBLIC_KEYS` while rotating `active.pem` so issued JWTs verify cleanly during the grace period.
- **Master key rotation (`novus-panel`):** Use `novus-panel rotate-master-key` with verified off-host backups.
- **Node credential rotation:** Audit via `novus-panel audit-node-credentials` and re-seal via `novus-panel seal-node-grpc-secrets --apply`.
- **Log minimization:** Nginx disables access/error logs for SSO callbacks and `/ws/instances/` streams; never log bearer tokens, client secrets, or TOTP seeds.
