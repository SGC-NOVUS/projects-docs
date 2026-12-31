---
id: module-loader-technical-spec
cluster: novus-os
category: modules-modules-loader
order: 50
status: deferred-v1.1
version: 1.0.0
title: "Loader Studio — техническая спецификация"
description: "Проверенный контракт манифеста, принадлежность Go-доменов, полный перечень файлов, карта эндпоинтов OpenAPI 3.1 и статус подписи релиза для модуля loader."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/loader/docs/technical-spec.md
managed_by: sync_private_docs
---
# Loader Studio — техническая спецификация

## 1. Соответствие манифеста и реестра

| Поле | Значение |
| --- | --- |
| **ID / Slug** | `loader` |
| **Версия (`module.json` на диске)** | `1.0.0` |
| **Версия (`registry/index.json`)** | `1.0.0` |
| **Категория / Ядро** | `content` / `is_core=false` |
| **Режим выполнения** | `plugin` |
| **Контракт платформы** | `panel-agent-api@1.0.0` |
| **Класс провайдера (устаревший манифест)** | `Novus\Modules\Loader\ServiceProvider` |
| **Совместимость (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(устаревшее поле PHP — фактическая среда выполнения Go `1.27`)* |
| **Устанавливается при начальной настройке** | `false`  |
| **Слот UI** | Боковая панель (`route: /loader`, `icon: download-cloud`, `order: 5`, `label: sidebar.loader`) |
| **Зависимости** | Нет |
| **Артефакты релиза (`releases/loader/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Принадлежность Go Control-Plane (`panel-core`)

- **Статус:** Отложено до v1.1 (fail-closed в Go)
- **Go-домен(ы):** Нет — намеренно отсутствует в среде выполнения Go `panel-core`
- **Срез OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **0 путей**, **0 операций**

## 3. Объявленные разрешения

- `platform.loader.read`
- `platform.loader.manage`

## 4. Проверенный перечень исходных файлов

### `src/Backend/` (6 файлов)

- `Routes/api_loader.php`
- `Services/Loader/LoaderProjectService.php`
- `Services/Loader/LoaderShortlinkConfig.php`
- `Services/Loader/LoaderTranscodeService.php`
- `Services/Loader/SftpAccessService.php`
- `Services/Loader/ShortlinkService.php`

### `src/Frontend/` (3 файла)

- `Loader/routes.ts`
- `Loader/style.css`
- `Loader/views/LoaderIndex.vue`

### `database/` (0 файлов)

*(нет)*

### `tests/` (0 файлов)

*(нет)*

### `src/Agent/` (0 файлов)

*(нет)*

## 5. Активная матрица эндпоинтов OpenAPI 3.1

В `panel-core` `0.12.1-dev` для этого модуля нет активных HTTP-маршрутов Go (в `docs/openapi.yaml` указано `paths: {}`).

## 6. Примечания по валидации и упаковке

- Запустите `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` из корня репозитория `modules`.
- Архивы релизов требуют наличия `.tar.gz`, `.sha256` и RSA-SHA256 `.sig.json`, подписанных ключом с ID `sgc-novus-modules`, перед запуском строгой проверки подписей (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Известные оговорки для этого модуля:

- Отложено до v1.1 — ноль активных Go-маршрутов и ноль путей OpenAPI 3.1 (`paths: {}`).
- Устаревшие PHP-файлы в `src/Backend/` являются неисполняемыми справочными артефактами.
