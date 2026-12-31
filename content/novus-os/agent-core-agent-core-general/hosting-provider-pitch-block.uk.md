---
id: agent-core-hosting-pitch
cluster: novus-os
category: agent-core-agent-core-general
order: 130
status: active
version: 0.8.1-dev
title: Короткий блок для хостинг-провайдерів
description: "Стислий готовий для партнерів огляд ефективності розгортання, ізоляції та обмежень ресурсів novus-agent."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/HOSTING_PROVIDER_PITCH_BLOCK.md
managed_by: sync_private_docs
---
# Короткий блок для хостинг-провайдерів

Розгортайте робочі навантаження **NOVUS-OS** на виділених серверах (bare-metal) або вузлах VPS за допомогою єдиного статичного Go-бінарника **Data-Plane** (`novus-agent`, `linux/amd64` та `linux/arm64`) — на обчислювальних вузлах не потрібен інтерпретатор або локальна база даних.

- **Передбачувані ліміти cgroup (через systemd drop-in):** `tiny` (`128M` RAM / `20%` CPU / `1024` завдань), `standard` (`256M` / `40%` / `2048`), `performance` (`512M` / `80%` / `4096`).
- **Багаторівневий захист транспорту:** TLS 1.3 / mTLS gRPC, підписи запитів HMAC-SHA256, захист від повторних атак, обмеження частоти запитів token-bucket та структуровані журнали аудиту.
- **Сувора межа файлової системи:** ізоляція типово `scoped_runtime` у каталозі `/var/lib/novus/volumes/{games,service,web}` із захистом від виходу через символічні посилання та завантаженням файлів лише через SFTP.
- **Безпечні самооновлення:** перевірені за SHA-256 оновлення (`checksums.txt`) з відкатом через `.bak` в `UpdateAgent`.
