---
id: agent-core-vfs
cluster: novus-os
category: agent-core-agent-core-operations
order: 80
status: active
version: 0.8.1-dev
title: "VFS і файлова система контейнерів"
description: "Режими ізоляції файлової системи (scoped_runtime і host_admin), захист від символічних посилань, сесії завантаження, ліміти розпакування архівів та виділене потокове завантаження через HTTPS."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/VFS.md
managed_by: sync_private_docs
---
# VFS і файлова система контейнерів

`pkg/vfs` забезпечує сувору ізоляцію файлової системи для всіх RPC керування файлами (`NovusRuntimeSurface.Vfs*`, `ContainerFs*` і підписаних інтентів `vfs.*`).

## Режими політики

| Режим | Дозволені кореневі каталоги | Поведінка під час запуску |
| --- | --- | --- |
| **`scoped_runtime`** *(типово)* | `NOVUS_AGENT_VFS_SCOPED_ROOTS` (типово: `/var/lib/novus/volumes/games`, `/var/lib/novus/volumes/service`, `/var/lib/novus/volumes/web`) | Стандартна виробнича ізоляція |
| **`host_admin`** | `/` | Лише явне ввімкнення через `NOVUS_AGENT_VFS_POLICY_MODE=host_admin`; записує попередження під час запуску |

Сумісність із застарілим псевдонімом: якщо задано лише змінну `NOVUS_AGENT_VFS_ALLOWED_ROOTS` (без `NOVUS_AGENT_VFS_POLICY_MODE`), завантажувач виводить попередження про застарілість і залишається в режимі `scoped_runtime`.

## Захист шляхів і символічних посилань

- `resolvePath()` відхиляє спроби обходу каталогів (`..`) і перевіряє, що цілі символічних посилань залишаються всередині активного списку дозволених кореневих каталогів, тому клієнтські контейнери не можуть вийти в `/etc/novus/`, `/var/lib/novus-panel/` або до бінарників хоста.
- Класичні сайти рівня хоста в `/www/sites/` ізолюються окремо через виділені інтенти `vhost.*`.

## Сесії завантаження та ліміти архівів

Відновлювані сесії завантаження зберігаються в пам'яті з **TTL 2 години**. Типові значення, які забезпечує `internal/config/config.go`:

| Ліміт | Змінна середовища | Типово |
| --- | --- | --- |
| Макс. розмір сесії завантаження | `NOVUS_AGENT_VFS_UPLOAD_MAX_BYTES` | `10 GiB` |
| Макс. розмір фрагмента завантаження | `NOVUS_AGENT_VFS_UPLOAD_MAX_CHUNK_BYTES` | `4 MiB` |
| Макс. розмір стиснутого архіву | `NOVUS_AGENT_VFS_EXTRACT_MAX_ARCHIVE_BYTES` | `512 MiB` |
| Макс. кількість записів в архіві | `NOVUS_AGENT_VFS_EXTRACT_MAX_ENTRIES` | `10000` |
| Макс. розмір одного розпакованого файлу | `NOVUS_AGENT_VFS_EXTRACT_MAX_ENTRY_BYTES` | `1 GiB` |
| Макс. загальний розмір розпакованих даних | `NOVUS_AGENT_VFS_EXTRACT_MAX_OUTPUT_BYTES` | `4 GiB` |

## Виділене потокове завантаження через HTTPS

Для великих завантажень із браузера безпосередньо на вузол увімкніть необов'язковий слухач лише для TLS, задавши всі чотири змінні `NOVUS_AGENT_UPLOAD_*` (див. [Конфігурація](CONFIGURATION.md)). Кожен запит `POST /api/v1/vfs/stream-upload` вимагає одноразовий підписаний тикет і дозволений `Origin`. Використовуйте HTTP/2 у точці термінації TLS, щоб браузери могли передавати тіла запитів Fetch у потоковому режимі без буферизації.

## Примітка щодо сервісу `NovusFileSystem`

Хоча `proto/novus_fs.proto` (`NovusFileSystem`) зареєстровано на сервері gRPC, наразі реалізовано лише `ReadFileStream`. Використовуйте `NovusRuntimeSurface.Vfs*` та `ContainerFs*` для отримання списку каталогів, перевірки метаданих (`stat`), запису, видалення, прав доступу, стиснення/розпакування й фрагментованих завантажень.
