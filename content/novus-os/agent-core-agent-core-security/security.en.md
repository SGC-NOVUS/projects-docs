---
id: agent-core-security
cluster: novus-os
category: agent-core-agent-core-security
order: 90
status: active
version: 0.8.1-dev
title: Agent-Core Security Model
description: Cryptographic transport guarantees, HMAC/replay/rate-limit enforcement,
  audit logging, license verification, SFTP restrictions, and operational security
  guidance.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/SECURITY.md
managed_by: sync_private_docs
---
# Agent-Core Security Model

`novus-agent` executes privileged Linux operations as `root`. Its defense-in-depth design ensures no browser or unauthenticated network caller can invoke host actions directly.

## Security Layers

1. **TLS 1.3 Mandatory Transport:** Both mTLS (`NOVUS_AGENT_GRPC_CLIENT_CA`) and server-TLS fallback pin `MinVersion: tls.VersionTLS13`. Production deployments should always enable mTLS so every RPC (including health and pairing) requires a trusted Panel client certificate.
2. **Node-to-Panel Lock (`agent.yaml`):** Encrypted with AES-256-GCM using `NOVUS_AGENT_STATE_ENCRYPTION_KEY`. Once paired, only requests carrying the locked `x-panel-uuid` are accepted.
3. **HMAC-SHA256 Request Signing:** Every privileged RPC and HTTP probe validates HMAC-SHA256 over the payload concatenated with `x-request-timestamp` within a default `±15s` clock-skew window.
4. **Replay Protection:** In-memory `ReplayGuard` rejects duplicate signatures within the clock-skew window.
5. **Rate Limiting:** Per-panel token bucket (`600` requests/min, burst `120` by default).
6. **VFS Containment:** `scoped_runtime` default with symlink-hardened path resolution.
7. **SFTP-Only Boundary:** The SSH listener on `:2022` rejects interactive shell and `exec` requests and verifies Panel-issued node/container-bound authorization tokens.
8. **Unix IPC Hardening:** `/run/novus/agent.sock` rejects `www-data` group ownership, defaults to `0660 root:novus-panel` (or `0600 root`), and allows only `agent.ping`, `ping`, and `status`.
9. **Structured Audit Logging:** JSON-lines security events written to stderr (`journalctl -u novus-agent`) when `NOVUS_AGENT_AUDIT_LOG_ENABLED=true`.
10. **Ed25519 License Verification:** Controlled by `NOVUS_LICENSE_ENFORCEMENT` (defaults to `off`). When set to `on` (or any non-empty value other than `off`), privileged RPCs require a valid token at `NOVUS_AGENT_LICENSE_FILE`.

## Operator Security Guidelines

- Keep `NOVUS_AGENT_HTTP_LISTEN` bound to `127.0.0.1:8080` — never expose it to public interfaces.
- Restrict TCP `9443` with UFW/security groups to trusted `novus-panel` egress IPs on remote nodes.
- Never commit or mount `/etc/novus/`, `agent.yaml`, TLS private keys, `ssh_host_rsa_key`, or license tokens into tenant containers.
- Rotate the HMAC master secret via `NovusAgent.RotateMasterSecret` and keep NTP synchronized on all hosts (`±15s` clock window).
- Run `sudo novus-agent generate-pairing-token` only when actively onboarding a node; tokens are single-use and hashed at rest.
