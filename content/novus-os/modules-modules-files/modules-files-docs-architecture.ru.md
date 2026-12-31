---
id: module-files-architecture
cluster: novus-os
category: modules-modules-files
order: 30
status: active
version: 1.1.0
title: Файлы и файловый менеджер VFS — архитектура
description: Принадлежность Go Control-Plane, путь выполнения агента, границы данных
  и примечания по среде выполнения для модуля files.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/files/docs/architecture.md
managed_by: sync_private_docs
---
# Файлы и файловый менеджер VFS — архитектура

> **Статус:** Активен (Go Control-Plane) · **Режим выполнения:** `plugin` · **Контракт:** `panel-agent-api@1.0.0`

## Граница владения

- **Control-Plane (`panel-core`):** `internal/domains/runtime` + `internal/domains/transport` (32 пути OpenAPI; выделенного Go-пакета `files` нет)
- **Устаревший манифест PHP-плагина (`modules/files/module.json`):** объявляет провайдер `Novus\Modules\Files\ServiceProvider` и `compatibility.php: >=8.5` как исторические метаданные плагина; актуальная среда выполнения работает строго на Go (`novus-panel` / `novus-id`).
- **Слот интерфейса:** Боковая панель (`route: /files`, `icon: folder-tree`, `order: 8`, `label: sidebar.files`)
- **Зависимости:** Нет

## Архитектурные примечания времени выполнения

- Все файловые операции выполняются на `novus-agent` через gRPC RPC `NovusRuntimeSurface.Vfs*` и `ContainerFs*` — обратите внимание, что `NovusFileSystem` реализует только `ReadFileStream` (1/6 RPC), поэтому вызывающие стороны не должны полагаться на его оставшиеся 5 заглушечных RPC.
- Режим изоляции по умолчанию на `novus-agent` — **`scoped_runtime`**, ограничивающий пути каталогами `/var/lib/novus/volumes/{games,service,web}` с защитой от выхода через симлинки. Расширение до `/` требует явной установки `NOVUS_AGENT_VFS_POLICY_MODE=host_admin`.
- Стандартные загрузки через обратный прокси Nginx допускают `64 MiB` на запрос для `/api/vfs/upload/`; возобновляемые фрагментированные загрузки по умолчанию используют фрагменты по `4 MiB` до `10 GiB` с TTL сессии `2h`.
- Опциональный выделенный HTTPS-слушатель потоковой загрузки на `novus-agent` (`NOVUS_AGENT_UPLOAD_*`, HTTP/2) принимает одноразовые подписанные панелью билеты загрузки (`/api/vfs/upload-ticket`), минуя прокси панели.
- Операции с архивами применяют ограничения безопасности (архив `512 MiB`, `10,000` записей, один распакованный файл `1 GiB`, общий распакованный размер `4 GiB`).

## Переменные окружения, влияющие на этот модуль

- `NOVUS_AGENT_VFS_POLICY_MODE` (по умолчанию `scoped_runtime`)
- `NOVUS_AGENT_UPLOAD_HTTPS_URL`
- `NOVUS_PANEL_UPLOAD_AGENT_ID`
- `NOVUS_AGENT_UPLOAD_*` (4 переменные на агенте)

## Структура исходных файлов (`modules/files/`)

| Слой | Количество файлов | Статус |
| --- | ---: | --- |
| `src/Backend/` | 9 | Устаревшая эталонная реализация на PHP |
| `src/Frontend/` | 16 | Исходники Vue / JS / CSS |
| `src/Agent/` | 0 | Логика хост-агента находится в `SGC-NOVUS/agent-core` |
| `database/` | 0 | Миграции PostgreSQL 18 (авторитетный набор в `panel-core/database/migrations_pg/`) |
| `tests/` | 0 | Автоматизированные тесты в этом репозитории модулей |

## Известные ограничения

- В архиве релиза `releases/files/1.1.0/` отсутствует файл `.sig.json`; `registry/index.json` по-прежнему указывает `1.0.0`.
- gRPC-сервис `NovusFileSystem` в `agent-core` реализует только `ReadFileStream` (1/6 RPC); активные файловые операции Go используют `NovusRuntimeSurface.Vfs*`.
- Некоторые устаревшие PHP-сервисы продублированы внутри `modules/services/src/Backend/Services/Runtime/`.
