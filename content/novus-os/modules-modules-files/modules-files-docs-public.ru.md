---
id: module-files-public
cluster: novus-os
category: modules-modules-files
order: 20
status: active
version: 1.1.0
title: Файлы и файловый менеджер VFS — публичная сводка
description: "Браузерный менеджер виртуальной файловой системы (VFS), редактор кода Monaco, возобновляемая чанковая загрузка, опциональная прямая потоковая HTTPS-загрузка на `novus-agent`, сжатие архивов..."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/files/docs/public.en.md
managed_by: sync_private_docs
---
# Файлы и файловый менеджер VFS

- **ID модуля:** `files`
- **Статус:** активен (Go Control-Plane)
- **Версия:** `1.1.0` (в реестре: `1.0.0`)
- **Режим выполнения:** `plugin`
- **Контракт платформы:** `panel-agent-api@1.0.0`
- **Активных путей OpenAPI 3.1:** 32 пути (32 операции)

## Краткий обзор

Браузерный менеджер виртуальной файловой системы (VFS), редактор кода Monaco, возобновляемая чанковая загрузка, опциональная прямая потоковая HTTPS-загрузка на `novus-agent`, сжатие и распаковка архивов с лимитами безопасности, доступ к ContainerFS, исправление прав файловых шлюзов и просмотр удаленных облачных хранилищ.

## Возможности

- Просмотр, получение метаданных (stat), чтение, скачивание, редактирование (Monaco Editor), запись, создание каталогов (mkdir), перемещение, копирование, удаление и изменение прав (chmod) файлов внутри изолированных томов среды выполнения (`/api/vfs/*`).
- Сжатие и распаковка архивов (`/api/vfs/compress`, `/api/vfs/extract`) с защитой от zip-бомб и ограничением размера.
- Выполнение возобновляемой чанковой загрузки (`upload/init`, `upload/chunk`, `upload/finalize`) и запрос билетов прямой загрузки на агент (`upload-ticket`).
- Просмотр и изменение файловых систем контейнеров (`/api/container-fs/{list,read,write,mkdir,delete,rename}`).
- Просмотр, хеширование, потоковая передача, создание каталогов и удаление объектов в подключенных облачных монтированиях (`/api/vfs/cloud/*`).
- Управление параметрами файловых шлюзов и запуск исправления прав доступа (`/api/file-gateways/{list,options,save,fix-permissions}`).

## Текущие ограничения и оговорки

- В архиве релиза `releases/files/1.1.0/` отсутствует файл `.sig.json`; в `registry/index.json` по-прежнему указана версия `1.0.0`.
- gRPC-сервис `NovusFileSystem` в `agent-core` реализует только `ReadFileStream` (1/6 RPC); активные Go-операции с файлами используют `NovusRuntimeSurface.Vfs*`.
- Некоторые устаревшие PHP-сервисы продублированы внутри `modules/services/src/Backend/Services/Runtime/`.

## Разрешения

- `platform.files.read`
- `platform.files.write`
