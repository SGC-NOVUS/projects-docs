---
id: operator-runbook-key-rotation
cluster: novus-os
category: panel-core-panel-core-operators
order: 50
status: active
version: 0.12.1-dev
title: Runbook — Key, Certificate & JWKS Rotation
description: Security runbook for rotating master.sealed, node.kek, novus-id RSA JWKS
  keys, internal ECDSA mTLS certificates, agent HMAC secrets, and OAuth2 secrets.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/operators/key-and-cert-rotation.md
managed_by: sync_private_docs
---
# Runbook: Key, Certificate & JWKS Rotation

- **Prerequisites:** Verified off-host encrypted backup of current `/etc/novus/` and PostgreSQL dumps.
- **Risk:** High — interrupting rotation mid-step can break decryption of stored secrets or reject active tokens.

## 1. Rotate Control-Plane Master Key (`master.sealed`)

```bash
sudo -u novus env $(grep -v '^#' /etc/novus/secrets/novus-panel.env | xargs) \
  /usr/local/bin/novus-panel rotate-master-key --help
```

Follow the command flags to rotate from the active key into `master.sealed.next`, promote atomically, restart `novus-panel`, and update your off-host backup immediately.

## 2. Rotate `novus-id` OIDC Signing Key (`active.pem` & JWKS)

To prevent invalidating active JWTs during rotation:

1. Extract the current public key from `/etc/novus/id-go/active.pem` and add it to `NOVUS_ID_RETIRED_JWKS_FILE` (or `NOVUS_ID_RETIRED_PUBLIC_KEYS`) in `/etc/novus/secrets/novus-id.env`.
2. Generate a new RSA-2048 PKCS#8 private key (`0600 novus_id:novus_id`) replacing `/etc/novus/id-go/active.pem`.
3. Restart `novus-id`: `systemctl restart novus-id`.
4. Verify both new and retired keys appear in `https://id.domain.com/.well-known/jwks.json`.
5. After token max lifetime elapses, remove the retired public key and restart `novus-id`.

## 3. Rotate Internal mTLS Certificates (`/etc/novus/tls/`)

- Leaf certificates (`agent.crt`, `panel-client.crt`) issued by `novus-installer` expire after **3 years**; the root CA (`ca.crt`) expires after **10 years**.
- Issue replacement leaf certificates signed by `ca.key` (`agent.crt` with SAN `DNS:localhost, IP:127.0.0.1`; `panel-client.crt` with `ClientAuth`), enforce `0600` on `.key` files, and restart `novus-agent` and `novus-panel`.
- Verify end-to-end mTLS using `novus-grpc-probe -insecure=false`.

## 4. Rotate Agent Master Secret & Node KEK

- **HMAC master secret:** Trigger rotation through `NovusAgent.RotateMasterSecret` (via Panel node settings) so both `novus-panel` and `agent.yaml` update atomically.
- **OAuth2 client secret (trusted system client):**
  ```bash
  sudo -u novus_id env $(grep -v '^#' /etc/novus/secrets/novus-id.env | xargs) \
    /usr/local/bin/novus-id client-rotate <client-id> https://panel.domain.com/api/auth/sso/callback
  ```
- **User-owned OAuth2 client secret:** Rotate directly inside Account Portal → **OAuth Apps** (`0082`).

## 5. Verification & Rollback

Confirm login (`panel.domain.com`), SSO discovery (`/.well-known/openid-configuration`), node telemetry (`online`), and `audit-node-credentials` exit code `0`. Retain the previous secret backup in offline storage until verification completes, then securely delete it according to retention policy.
