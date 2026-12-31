---
id: module-files-public
cluster: novus-os
category: modules-modules-files
order: 20
status: active
version: 1.1.0
title: Файли та файловий менеджер VFS — публічне зведення
description: "Браузерний менеджер віртуальної файлової системи (VFS), редактор коду Monaco, відновлюване чанкове завантаження, опціональне пряме потокове HTTPS-завантаження на `novus-agent`, стиснення архівів..."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/files/docs/public.en.md
managed_by: sync_private_docs
---
# Файли та файловий менеджер VFS

- **ID модуля:** `files`
- **Статус:** активний (Go Control-Plane)
- **Версія:** `1.1.0` (у реєстрі: `1.0.0`)
- **Режим виконання:** `plugin`
- **Контракт платформи:** `panel-agent-api@1.0.0`
- **Активних шляхів OpenAPI 3.1:** 32 шляхи (32 операції)

## Короткий огляд

Браузерний менеджер віртуальної файлової системи (VFS), редактор коду Monaco, відновлюване чанкове завантаження, опціональне пряме потокове HTTPS-завантаження на `novus-agent`, стиснення та розпакування архівів із лімітами безпеки, доступ до ContainerFS, виправлення прав файлових шлюзів і перегляд віддалених хмарних сховищ.

## Можливості

- Перегляд, отримання метаданих (stat), читання, завантаження, редагування (Monaco Editor), запис, створення каталогів (mkdir), переміщення, копіювання, видалення та зміна прав (chmod) файлів усередині ізольованих томів середовища виконання (`/api/vfs/*`).
- Стиснення та розпакування архівів (`/api/vfs/compress`, `/api/vfs/extract`) із захистом від zip-бомб та обмеженням розміру.
- Виконання відновлюваного чанкового завантаження (`upload/init`, `upload/chunk`, `upload/finalize`) і запит квитків прямого завантаження на агент (`upload-ticket`).
- Перегляд і зміна файлових систем контейнерів (`/api/container-fs/{list,read,write,mkdir,delete,rename}`).
- Перегляд, хешування, потокове передавання, створення каталогів і видалення об'єктів у підключених хмарних монтуваннях (`/api/vfs/cloud/*`).
- Керування параметрами файлових шлюзів і запуск виправлення прав доступу (`/api/file-gateways/{list,options,save,fix-permissions}`).

## Поточні обмеження та застереження

- В архіві релізу `releases/files/1.1.0/` відсутній файл `.sig.json`; у `registry/index.json` досі зазначено версію `1.0.0`.
- gRPC-сервіс `NovusFileSystem` в `agent-core` реалізує лише `ReadFileStream` (1/6 RPC); активні Go-операції з файлами використовують `NovusRuntimeSurface.Vfs*`.
- Деякі застарілі PHP-сервіси продубльовано всередині `modules/services/src/Backend/Services/Runtime/`.

## Дозволи

- `platform.files.read`
- `platform.files.write`
