---
id: agent-core-footprint-one-pager
cluster: novus-os
category: agent-core-agent-core-general
order: 120
status: active
version: 0.8.1-dev
title: "Короткий огляд ресурсів NOVUS Agent"
description: "Стисле зведення споживання ресурсів, профілю безпеки та експлуатаційного профілю для вузлів Data-Plane із novus-agent."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/AGENT_FOOTPRINT_ONE_PAGER.md
managed_by: sync_private_docs
---
# Короткий огляд ресурсів NOVUS Agent

`novus-agent` — це легкий Go-демон **Data-Plane** («руки й ноги»), який працює на керованих Linux-вузлах і підключається до `novus-panel` через gRPC поверх TLS 1.3 / mTLS.

## Знімок споживання ресурсів (`v0.8.1-dev`)

- **Середовище виконання:** Єдиний статичний Go-бінарник (`CGO_ENABLED=0`, `linux/amd64` і `linux/arm64`); на керованих вузлах не потрібні PHP, Node.js, Python чи база даних.
- **Еталон локальної неочищеної (unstripped) збірки:** ~32 MiB; очищені релізні збірки (`-ldflags="-s -w"`) займають менше місця.
- **Без конфігураційних файлів демона:** Налаштовується через змінні середовища (`/etc/novus/novus-agent.env`); зашифрований стан сполучення зберігається в `/etc/novus/agent.yaml`.

## Профілі ресурсів systemd

Застосовуються через `/etc/systemd/system/novus-agent.service.d/20-resource-profile.conf` (налаштовується `novus-installer` на основі `NOVUS_AGENT_RESOURCE_PROFILE` у `/etc/novus/novus-agent.env`):

| Профіль | `MemoryMax` | `CPUQuota` | `TasksMax` | Типовий сценарій |
| --- | --- | --- | --- | --- |
| `tiny` | `128M` | `20%` | `1024` | Невеликі VPS / граничні вузли |
| `standard` *(типово)* | `256M` | `40%` | `2048` | Універсальні веб- та ігрові вузли |
| `performance` | `512M` | `80%` | `4096` | Високонавантажені вузли Docker / резервного копіювання |

*(Примітка: змінна `NOVUS_AGENT_RESOURCE_PROFILE` використовується обгорткою drop-in файлу systemd, а не самим Go-бінарником `novus-agent`.)*

## Зведення з безпеки

- Обов'язковий TLS 1.3 із необов'язковим mTLS (`NOVUS_AGENT_GRPC_CLIENT_CA`).
- Підпис HMAC-SHA256, допустиме розходження годинника `±15s`, Replay Guard, обмеження частоти на панель (`600/min`, сплеск `120`), журнали аудиту у форматі JSON-lines.
- Ізоляція VFS у режимі `scoped_runtime` за замовчуванням у каталозі `/var/lib/novus/volumes/{games,service,web}`.
- Слухач сумісності SSH лише для SFTP (`:2022`) — без інтерактивної оболонки чи можливості виконання команд (`exec`).
