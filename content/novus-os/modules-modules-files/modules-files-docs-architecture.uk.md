---
id: module-files-architecture
cluster: novus-os
category: modules-modules-files
order: 30
status: active
version: 1.1.0
title: Файли та файловий менеджер VFS — архітектура
description: Належність Go Control-Plane, шлях виконання агента, межі даних та
  примітки щодо середовища виконання для модуля files.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/files/docs/architecture.md
managed_by: sync_private_docs
---
# Файли та файловий менеджер VFS — архітектура

> **Статус:** Активний (Go Control-Plane) · **Режим виконання:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Межа володіння

- **Control-Plane (`panel-core`):** `internal/domains/runtime` + `internal/domains/transport` (32 шляхи OpenAPI; виділеного Go-пакета `files` немає)
- **Застарілий маніфест PHP-плагіна (`modules/files/module.json`):** оголошує провайдер `Novus\Modules\Files\ServiceProvider` і `compatibility.php: >=8.5` як історичні метадані плагіна; актуальне середовище виконання працює суворо на Go (`novus-panel` / `novus-id`).
- **Слот інтерфейсу:** Бічна панель (`route: /files`, `icon: folder-tree`, `order: 8`, `label: sidebar.files`)
- **Залежності:** Немає

## Архітектурні примітки часу виконання

- Усі файлові операції виконуються на `novus-agent` через gRPC RPC `NovusRuntimeSurface.Vfs*` і `ContainerFs*` — зверніть увагу, що `NovusFileSystem` реалізує лише `ReadFileStream` (1/6 RPC), тому сторони, що викликають, не повинні покладатися на його решту 5 заглушкових RPC.
- Режим ізоляції за замовчуванням на `novus-agent` — **`scoped_runtime`**, що обмежує шляхи каталогами `/var/lib/novus/volumes/{games,service,web}` із захистом від виходу через симлінки. Розширення до `/` вимагає явного встановлення `NOVUS_AGENT_VFS_POLICY_MODE=host_admin`.
- Стандартні завантаження через зворотний проксі Nginx допускають `64 MiB` на запит для `/api/vfs/upload/`; відновлювані фрагментовані завантаження за замовчуванням використовують фрагменти по `4 MiB` до `10 GiB` із TTL сесії `2h`.
- Опціональний виділений HTTPS-слухач потокового завантаження на `novus-agent` (`NOVUS_AGENT_UPLOAD_*`, HTTP/2) приймає одноразові підписані панеллю квитки завантаження (`/api/vfs/upload-ticket`), оминаючи проксі панелі.
- Операції з архівами застосовують обмеження безпеки (архів `512 MiB`, `10,000` записів, один розпакований файл `1 GiB`, загальний розпакований розмір `4 GiB`).

## Змінні середовища, що впливають на цей модуль

- `NOVUS_AGENT_VFS_POLICY_MODE` (за замовчуванням `scoped_runtime`)
- `NOVUS_AGENT_UPLOAD_HTTPS_URL`
- `NOVUS_PANEL_UPLOAD_AGENT_ID`
- `NOVUS_AGENT_UPLOAD_*` (4 змінні на агенті)

## Структура вихідних файлів (`modules/files/`)

| Шар | Кількість файлів | Статус |
| --- | ---: | --- |
| `src/Backend/` | 9 | Застаріла еталонна реалізація на PHP |
| `src/Frontend/` | 16 | Вихідні файли Vue / JS / CSS |
| `src/Agent/` | 0 | Логіка хост-агента міститься в `SGC-NOVUS/agent-core` |
| `database/` | 0 | Міграції PostgreSQL 18 (авторитетний набір у `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Автоматизовані тести в цьому репозиторії модулів |

## Відомі обмеження

- В архіві релізу `releases/files/1.1.0/` відсутній файл `.sig.json`; `registry/index.json` усе ще вказує `1.0.0`.
- gRPC-сервіс `NovusFileSystem` в `agent-core` реалізує лише `ReadFileStream` (1/6 RPC); активні файлові операції Go використовують `NovusRuntimeSurface.Vfs*`.
- Деякі застарілі PHP-сервіси продубльовано всередині `modules/services/src/Backend/Services/Runtime/`.
