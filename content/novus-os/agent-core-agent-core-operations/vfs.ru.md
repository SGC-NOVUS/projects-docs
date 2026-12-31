---
id: agent-core-vfs
cluster: novus-os
category: agent-core-agent-core-operations
order: 80
status: active
version: 0.8.1-dev
title: "VFS и файловая система контейнеров"
description: "Режимы изоляции файловой системы (scoped_runtime и host_admin), защита от символических ссылок, сессии загрузки, лимиты распаковки архивов и выделенная потоковая загрузка по HTTPS."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/VFS.md
managed_by: sync_private_docs
---
# VFS и файловая система контейнеров

`pkg/vfs` обеспечивает строгую изоляцию файловой системы для всех RPC управления файлами (`NovusRuntimeSurface.Vfs*`, `ContainerFs*` и подписанных интентов `vfs.*`).

## Режимы политики

| Режим | Разрешённые корневые каталоги | Поведение при запуске |
| --- | --- | --- |
| **`scoped_runtime`** *(по умолчанию)* | `NOVUS_AGENT_VFS_SCOPED_ROOTS` (по умолчанию: `/var/lib/novus/volumes/games`, `/var/lib/novus/volumes/service`, `/var/lib/novus/volumes/web`) | Стандартная производственная изоляция |
| **`host_admin`** | `/` | Только явное включение через `NOVUS_AGENT_VFS_POLICY_MODE=host_admin`; записывает предупреждение при запуске |

Совместимость с устаревшим псевдонимом: если задана только переменная `NOVUS_AGENT_VFS_ALLOWED_ROOTS` (без `NOVUS_AGENT_VFS_POLICY_MODE`), загрузчик выдаёт предупреждение об устаревании и остаётся в режиме `scoped_runtime`.

## Защита путей и символических ссылок

- `resolvePath()` отклоняет попытки обхода каталогов (`..`) и проверяет, что цели символических ссылок остаются внутри активного списка разрешённых корневых каталогов, поэтому арендаторские контейнеры не могут выйти в `/etc/novus/`, `/var/lib/novus-panel/` или к бинарникам хоста.
- Классические сайты уровня хоста в `/www/sites/` изолируются отдельно через выделенные интенты `vhost.*`.

## Сессии загрузки и лимиты архивов

Возобновляемые сессии загрузки хранятся в памяти с **TTL 2 часа**. Значения по умолчанию, обеспечиваемые `internal/config/config.go`:

| Лимит | Переменная окружения | По умолчанию |
| --- | --- | --- |
| Макс. размер сессии загрузки | `NOVUS_AGENT_VFS_UPLOAD_MAX_BYTES` | `10 GiB` |
| Макс. размер фрагмента загрузки | `NOVUS_AGENT_VFS_UPLOAD_MAX_CHUNK_BYTES` | `4 MiB` |
| Макс. размер сжатого архива | `NOVUS_AGENT_VFS_EXTRACT_MAX_ARCHIVE_BYTES` | `512 MiB` |
| Макс. число записей в архиве | `NOVUS_AGENT_VFS_EXTRACT_MAX_ENTRIES` | `10000` |
| Макс. размер одного распакованного файла | `NOVUS_AGENT_VFS_EXTRACT_MAX_ENTRY_BYTES` | `1 GiB` |
| Макс. общий размер распакованных данных | `NOVUS_AGENT_VFS_EXTRACT_MAX_OUTPUT_BYTES` | `4 GiB` |

## Выделенная потоковая загрузка по HTTPS

Для крупных загрузок из браузера напрямую на узел включите необязательный слушатель только для TLS, задав все четыре переменные `NOVUS_AGENT_UPLOAD_*` (см. [Конфигурация](CONFIGURATION.md)). Каждый запрос `POST /api/v1/vfs/stream-upload` требует одноразовый подписанный тикет и разрешённый `Origin`. Используйте HTTP/2 в точке терминации TLS, чтобы браузеры могли передавать тела запросов Fetch в потоковом режиме без буферизации.

## Примечание о сервисе `NovusFileSystem`

Хотя `proto/novus_fs.proto` (`NovusFileSystem`) зарегистрирован на сервере gRPC, на текущий момент реализован только `ReadFileStream`. Используйте `NovusRuntimeSurface.Vfs*` и `ContainerFs*` для получения списка каталогов, проверки метаданных (`stat`), записи, удаления, прав доступа, сжатия/распаковки и фрагментированных загрузок.
