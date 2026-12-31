---
id: agent-core-hosting-pitch
cluster: novus-os
category: agent-core-agent-core-general
order: 130
status: active
version: 0.8.1-dev
title: Краткий блок для хостинг-провайдеров
description: "Короткий готовый для партнеров обзор эффективности развертывания, изоляции и ограничений ресурсов novus-agent."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/HOSTING_PROVIDER_PITCH_BLOCK.md
managed_by: sync_private_docs
---
# Краткий блок для хостинг-провайдеров

Развертывайте рабочие нагрузки **NOVUS-OS** на выделенных серверах (bare-metal) или узлах VPS с помощью единого статического Go-бинарника **Data-Plane** (`novus-agent`, `linux/amd64` и `linux/arm64`) — на вычислительных узлах не требуется интерпретатор или локальная база данных.

- **Предсказуемые лимиты cgroup (через systemd drop-in):** `tiny` (`128M` RAM / `20%` CPU / `1024` задач), `standard` (`256M` / `40%` / `2048`), `performance` (`512M` / `80%` / `4096`).
- **Многоуровневая защита транспорта:** TLS 1.3 / mTLS gRPC, подписи запросов HMAC-SHA256, защита от повторных атак, ограничение частоты запросов token-bucket и структурированные журналы аудита.
- **Строгая граница файловой системы:** изоляция по умолчанию `scoped_runtime` в каталоге `/var/lib/novus/volumes/{games,service,web}` с защитой от выхода через символические ссылки и входом файлов только по SFTP.
- **Безопасные самообновления:** проверенные по SHA-256 обновления (`checksums.txt`) с откатом через `.bak` в `UpdateAgent`.
