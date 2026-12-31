---
id: operator-runbook-databases-dr
cluster: novus-os
category: panel-core-panel-core-operators
order: 40
status: active
version: 0.12.1-dev
title: "Ранбук — Міграції баз даних та аварійне відновлення"
description: "Експлуатаційний ранбук (Day-2 та DR) для міграцій PostgreSQL 18, перевірки резервних копій через Restore Drills, зовнішнього резервного копіювання секретів і повного відновлення Control-Plane."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/operators/databases-and-dr.md
managed_by: sync_private_docs
---
# Ранбук: міграції баз даних та аварійне відновлення

- **Передумови:** клієнтські утиліти PostgreSQL 18 (`psql`, `pg_dump`, `pg_restore`), зашифроване зовнішнє сховище резервних копій.
- **Ризик:** високий — міграції схеми та відновлення впливають на стан Control-Plane (`novus_os`, `novus_id`, `novus_sd`). Завжди спочатку створюйте резервну копію.

## 1. Резервне копіювання PostgreSQL перед оновленням

```bash
TS="$(date -u +%Y%m%dT%H%M%SZ)"
for db in novus_os novus_id novus_sd; do
  sudo -u postgres pg_dump -Fc "$db" > "/root/pg-backup-${db}-${TS}.dump"
done
```

Зберігайте дампи в зашифрованому вигляді за межами хоста разом із комплектом секретів нижче.

## 2. Застосування міграцій

```bash
export NOVUS_PG_MIGRATIONS_DIR="/opt/novus-deploy/database/migrations_pg"
# Local PostgreSQL
MIGRATE_AS_DATABASE_OWNER=1 GRANT_PANEL_RUNTIME=1 bash /opt/novus-deploy/deploy/migrate-postgres.sh
# External PostgreSQL (requires NOVUS_POSTGRES_DSN, NOVUS_ID_POSTGRES_DSN, NOVUS_SD_POSTGRES_DSN)
MIGRATE_AS_DATABASE_OWNER=0 GRANT_PANEL_RUNTIME=0 bash /opt/novus-deploy/deploy/migrate-postgres.sh
```

Примітка: обидві міграції `0024_novus_os_vfs_upload_sessions_pg18.sql` та `0024_panel_backup_artifacts_pg18.sql` є ідемпотентними й застосовуються безпечно.

> **Перевірка прав ролей:** після базової міграції переконайтеся, що для ролі `db_manager` (у `0014`/`0042` успадковує лише `viewer`) і дозволів `platform.registry.{read,admin}` (`0029`) призначено явні записи в `role_permissions`, якщо вони використовуються в продакшені. Для `POST /api/databases/restore/copy` і `GET /api/databases/restore/copy/status` підтвердьте активність **mTLS** (`NOVUS_AGENT_GRPC_CLIENT_CA`) та наявність `proxy_read_timeout 620s` у конфігурації Nginx.

## 3. Автоматизовані Restore Drills

Перейдіть до розділу **Ресурси → Резервні копії** та переконайтеся, що заплановані перевірки **Restore Drills** (`restore_drill_worker`) показують зелений статус. На резервну копію, яка не пройшла Restore Drill, не слід покладатися під час аварійного відновлення (DR).

## 4. Повне DR-відновлення Control-Plane

1. Підготуйте чистий хост Linux і встановіть сумісні версії `novus-panel`, `novus-id` та `novus-agent`.
2. Зупиніть служби: `systemctl stop novus-panel novus-id novus-agent`.
3. Відновіть комплект секретів:
   - `/etc/novus/secrets/master.sealed` (перепакуйте, якщо змінилися `/etc/machine-id` або основна MAC-адреса — див. `key-and-cert-rotation.md`)
   - `/etc/novus/secrets/novus-panel.env` та `novus-id.env`
   - `/etc/novus/panel-go/node.kek`
   - `/etc/novus/id-go/active.pem`
   - `/etc/novus/tls/`
   - `/etc/novus/agent.yaml` і `NOVUS_AGENT_STATE_ENCRYPTION_KEY`
4. Відновіть усі три бази даних PostgreSQL:
   ```bash
   for db in novus_os novus_id novus_sd; do
     sudo -u postgres pg_restore --clean --if-exists -d "$db" "/root/pg-backup-${db}-${TS}.dump"
   done
   ```
5. Запустіть служби (`systemctl start novus-id novus-panel novus-agent`) і перевірте `/api/health`, вхід до системи та телеметрію вузлів.

## 5. Відкат

Якщо міграція оновлення завершилася помилкою, зупиніть `novus-panel` і `novus-id`, відновіть файли `.dump`, створені перед оновленням, поверніть попередні бінарні файли та перезапустіть служби.
