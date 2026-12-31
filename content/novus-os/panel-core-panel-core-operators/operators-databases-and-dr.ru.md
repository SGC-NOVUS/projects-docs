---
id: operator-runbook-databases-dr
cluster: novus-os
category: panel-core-panel-core-operators
order: 40
status: active
version: 0.12.1-dev
title: "Ранбук — Миграции баз данных и аварийное восстановление"
description: "Эксплуатационный ранбук (Day-2 и DR) для миграций PostgreSQL 18, проверки резервных копий с помощью Restore Drills, резервного копирования секретов за пределами хоста и полного восстановления Control-Plane."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/operators/databases-and-dr.md
managed_by: sync_private_docs
---
# Ранбук: миграции баз данных и аварийное восстановление

- **Предварительные требования:** клиентские утилиты PostgreSQL 18 (`psql`, `pg_dump`, `pg_restore`), зашифрованное внешнее хранилище резервных копий.
- **Риск:** высокий — миграции схемы и восстановление влияют на состояние Control-Plane (`novus_os`, `novus_id`, `novus_sd`). Всегда сначала создавайте резервную копию.

## 1. Резервное копирование PostgreSQL перед обновлением

```bash
TS="$(date -u +%Y%m%dT%H%M%SZ)"
for db in novus_os novus_id novus_sd; do
  sudo -u postgres pg_dump -Fc "$db" > "/root/pg-backup-${db}-${TS}.dump"
done
```

Храните дампы в зашифрованном виде за пределами хоста вместе с комплектом секретов ниже.

## 2. Применение миграций

```bash
export NOVUS_PG_MIGRATIONS_DIR="/opt/novus-deploy/database/migrations_pg"
# Local PostgreSQL
MIGRATE_AS_DATABASE_OWNER=1 GRANT_PANEL_RUNTIME=1 bash /opt/novus-deploy/deploy/migrate-postgres.sh
# External PostgreSQL (requires NOVUS_POSTGRES_DSN, NOVUS_ID_POSTGRES_DSN, NOVUS_SD_POSTGRES_DSN)
MIGRATE_AS_DATABASE_OWNER=0 GRANT_PANEL_RUNTIME=0 bash /opt/novus-deploy/deploy/migrate-postgres.sh
```

Примечание: обе миграции `0024_novus_os_vfs_upload_sessions_pg18.sql` и `0024_panel_backup_artifacts_pg18.sql` идемпотентны и применяются безопасно.

> **Проверка прав ролей:** после базовой миграции убедитесь, что для роли `db_manager` (в `0014`/`0042` наследует только `viewer`) и разрешений `platform.registry.{read,admin}` (`0029`) назначены явные записи в `role_permissions`, если они используются в продакшене. Для эндпоинтов `POST /api/databases/restore/copy` и `GET /api/databases/restore/copy/status` подтвердите активность **mTLS** (`NOVUS_AGENT_GRPC_CLIENT_CA`) и наличие `proxy_read_timeout 620s` в конфигурации Nginx.

## 3. Автоматизированные Restore Drills

Перейдите в раздел **Ресурсы → Резервные копии** и убедитесь, что плановые проверки **Restore Drills** (`restore_drill_worker`) отображают зелёный статус. На резервную копию, которая не прошла Restore Drill, нельзя полагаться при аварийном восстановлении (DR).

## 4. Полное DR-восстановление Control-Plane

1. Подготовьте чистый хост Linux и установите совместимые версии `novus-panel`, `novus-id` и `novus-agent`.
2. Остановите службы: `systemctl stop novus-panel novus-id novus-agent`.
3. Восстановите комплект секретов:
   - `/etc/novus/secrets/master.sealed` (переупакуйте, если изменились `/etc/machine-id` или основной MAC-адрес — см. `key-and-cert-rotation.md`)
   - `/etc/novus/secrets/novus-panel.env` и `novus-id.env`
   - `/etc/novus/panel-go/node.kek`
   - `/etc/novus/id-go/active.pem`
   - `/etc/novus/tls/`
   - `/etc/novus/agent.yaml` и `NOVUS_AGENT_STATE_ENCRYPTION_KEY`
4. Восстановите все три базы данных PostgreSQL:
   ```bash
   for db in novus_os novus_id novus_sd; do
     sudo -u postgres pg_restore --clean --if-exists -d "$db" "/root/pg-backup-${db}-${TS}.dump"
   done
   ```
5. Запустите службы (`systemctl start novus-id novus-panel novus-agent`) и проверьте `/api/health`, вход в систему и телеметрию узлов.

## 5. Откат

Если миграция обновления завершилась ошибкой, остановите `novus-panel` и `novus-id`, восстановите файлы `.dump`, снятые перед обновлением, верните предыдущие бинарные файлы и перезапустите службы.
