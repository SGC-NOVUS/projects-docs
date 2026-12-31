---
id: agent-core-footprint-one-pager
cluster: novus-os
category: agent-core-agent-core-general
order: 120
status: active
version: 0.8.1-dev
title: "Краткий обзор ресурсов NOVUS Agent"
description: "Краткая сводка потребления ресурсов, профиля безопасности и эксплуатационного профиля для узлов Data-Plane с novus-agent."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/AGENT_FOOTPRINT_ONE_PAGER.md
managed_by: sync_private_docs
---
# Краткий обзор ресурсов NOVUS Agent

`novus-agent` — это лёгкий Go-демон **Data-Plane** («руки и ноги»), который работает на управляемых Linux-узлах и подключается к `novus-panel` по gRPC через TLS 1.3 / mTLS.

## Снимок потребления ресурсов (`v0.8.1-dev`)

- **Среда выполнения:** Единый статический Go-бинарник (`CGO_ENABLED=0`, `linux/amd64` и `linux/arm64`); на управляемых узлах не требуются PHP, Node.js, Python или база данных.
- **Эталон локальной неочищенной (unstripped) сборки:** ~32 MiB; очищенные релизные сборки (`-ldflags="-s -w"`) занимают меньше места.
- **Без конфигурационных файлов демона:** Настраивается через переменные окружения (`/etc/novus/novus-agent.env`); зашифрованное состояние сопряжения хранится в `/etc/novus/agent.yaml`.

## Профили ресурсов systemd

Применяются через `/etc/systemd/system/novus-agent.service.d/20-resource-profile.conf` (настраивается `novus-installer` на основе `NOVUS_AGENT_RESOURCE_PROFILE` в `/etc/novus/novus-agent.env`):

| Профиль | `MemoryMax` | `CPUQuota` | `TasksMax` | Типичный сценарий |
| --- | --- | --- | --- | --- |
| `tiny` | `128M` | `20%` | `1024` | Небольшие VPS / граничные узлы |
| `standard` *(по умолчанию)* | `256M` | `40%` | `2048` | Универсальные веб- и игровые узлы |
| `performance` | `512M` | `80%` | `4096` | Высоконагруженные узлы Docker / резервного копирования |

*(Примечание: переменная `NOVUS_AGENT_RESOURCE_PROFILE` используется обёрткой drop-in файла systemd, а не самим Go-бинарником `novus-agent`.)*

## Сводка по безопасности

- Обязательный TLS 1.3 с необязательным mTLS (`NOVUS_AGENT_GRPC_CLIENT_CA`).
- Подпись HMAC-SHA256, допустимое расхождение часов `±15s`, Replay Guard, ограничение частоты на панель (`600/min`, всплеск `120`), журналы аудита в формате JSON-lines.
- Изоляция VFS в режиме `scoped_runtime` по умолчанию в каталоге `/var/lib/novus/volumes/{games,service,web}`.
- Слушатель совместимости SSH только для SFTP (`:2022`) — без интерактивной оболочки или возможности выполнения команд (`exec`).
