---
id: panel-core-nomenclature-reference
cluster: novus-os
category: panel-core-panel-core-reference
order: 60
status: active
version: 0.12.1-dev
title: Public Nomenclature & ID Sequence Reference
description: Complete specification of NOVUS-OS dual-layer identifiers (UUIDv7 internal
  + monotonic NID/NOD/NGP/SVC/WEB/TRX/TCK/AUD public IDs), PostgreSQL 18 shared/individual
  counters, API contract, and rollback rules.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/reference/nomenclature.md
managed_by: sync_private_docs
---
# Public Nomenclature & ID Sequence Reference

NOVUS-OS enforces a strict two-layer identifier model:

1. **Internal Layer (Control-Plane & Persistence):** Immutable **RFC 9562 UUIDv7** (128-bit, time-ordered for optimal PostgreSQL 18 B-Tree clustering). Never exposed as operator-facing ticket/account numbers.
2. **Public Presentation Layer (Business Nomenclature):** Structured, monotonic, human-readable identifiers (for example, `NID-0000000`, `NOD-001`, `NGP-001`, `SVC-001`, `TRX-0045000`, `TCK-0012345`).

Backed by PostgreSQL 18 tables **`novus_id.nomenclature_sequences`** and **`novus_id.nomenclature_counters`** (migrations `0015`–`0018`), handled by `core-go/internal/domains/nomenclature` (11 mux routes).

---

## 1. Standard Sequence Catalog

### Infrastructure & Workloads
| Prefix | Sequence Key | Entity | Typical Individual Format | Width |
| --- | --- | --- | --- | ---: |
| **`NOD-`** | `infra.node` | Physical/virtual node | `NOD-001` | 3 |
| **`NGP-`** | `instance.game` | Game server (Novus Game Point) | `NGP-001` | 3 |
| **`SVC-`** | `instance.service` | Service app / bot container | `SVC-001` | 3 |
| **`WEB-`** | `instance.web` | Docker web container / site | `WEB-001` | 3 |
| **`GRP-`** | `infra.group` | Cluster pool / node group | `GRP-001` | 3 |
| **`SVC-SYS-`** | `infra.service` | System platform daemon | `SVC-SYS-001` | 3 |

### Identity & Finance
| Prefix | Sequence Key | Entity | Typical Format | Width |
| --- | --- | --- | --- | ---: |
| **`NID-`** | `identity.nid` | NOVUS•ID account (`NID-0000000` reserved for initial `global_admin` by `novus-installer` `v0.2.4-dev+`) | `NID-0000000` | 7 |
| **`SES-`** | `identity.session` | User session / token reference | `SES-0000001` | 7 |
| **`TRX-`** | `finance.trx` | Financial transaction | `TRX-0000001` | 7 |

### Support, Audit, Templates & Docs
| Prefix | Sequence Key | Entity | Typical Format | Width |
| --- | --- | --- | --- | ---: |
| **`TCK-`** | `support.ticket` | Support ticket | `TCK-0000002` | 7 |
| **`MSG-`** | `support.message` | Ticket message | `MSG-0000003` | 7 |
| **`AUD-`** | `audit.event` | Audit log entry | `AUD-0000004` | 7 |
| **`MTX-`** | `runtime.matrix` | Matrix / Docker template | `MTX-0000005` | 7 |
| **`DOC-`** | `docs.article` | Documentation / KB article | `DOC-0000006` | 7 |

---

## 2. Shared vs Individual Counter Mode & Monotonicity

- **Shared mode (`shared`):** Draws the next number from one global high-water sequence across all types (default start `0`, width `7`, step `+1`). On a clean install, `0` is reserved for the initial `identity.nid` (`NID-0000000`).
- **Individual mode (`individual`):** Uses per-row `next_value`, `pad_length` (`1..20`), and step range (`min_step`/`max_step` `1..1000000`, `max >= min`).
- **Serialization & anti-reuse:** Every allocation locks the shared counter row via PostgreSQL **`SELECT ... FOR UPDATE`**. Issuing an individual ID also advances the shared high-water mark so switching modes can never repeat an already-issued number.
- **Strict monotonicity:** Lowering a counter below the high-water mark fails with **`409 counter_value_would_repeat_id`**.

---

## 3. UI & API Contract

Available in **Administration → Settings → Nomenclature** (`/settings`, `SettingsNomenclatureTab.vue`). Requires **`platform.settings.manage`**.

Both `/api/settings/nomenclature/*` and `/api/nomenclature/*` (plus `GET /api/instances/next-id`) are served:

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/api/settings/nomenclature` (alias `/api/nomenclature`) | Returns all sequences, `shared_counter`, and metadata |
| `POST` | `/api/settings/nomenclature/batch` | Updates shared counter (`{"action":"update_shared","start_value":1,"pad_length":7,"min_step":1,"max_step":1}`) |
| `POST` | `/api/settings/nomenclature/update` | Updates one sequence (`name` `<=191`, `prefix` `<=32`, `description` `<=255`, `counter_mode`, `pad_length`, `min_step`, `max_step`, `next_value`) |
| `POST` | `/api/settings/nomenclature/reset` | Resets one sequence metadata (`{"sequence_key":"infra.node"}`) |
| `POST` | `/api/settings/nomenclature/preview` | Formats a preview (`{"prefix":"NOD-","value":0,"padding":3}` → `NOD-000`) |

---

## 4. Backup & Rollback Safety

- Always back up `novus_id` before running schema migrations.
- Do **not** drop `nomenclature_sequences` or `nomenclature_counters` independently — they persist the high-water mark preventing ID collisions.
- For rollback, restore a matched database backup + application binary release together.
