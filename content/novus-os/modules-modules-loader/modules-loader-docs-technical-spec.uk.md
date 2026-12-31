---
id: module-loader-technical-spec
cluster: novus-os
category: modules-modules-loader
order: 50
status: deferred-v1.1
version: 1.0.0
title: "Loader Studio — технічна специфікація"
description: "Перевірений контракт маніфеста, належність Go-доменів, повний перелік файлів, карта ендпоінтів OpenAPI 3.1 та статус підпису релізу для модуля loader."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/loader/docs/technical-spec.md
managed_by: sync_private_docs
---
# Loader Studio — технічна специфікація

## 1. Відповідність маніфеста та реєстру

| Поле | Значення |
| --- | --- |
| **ID / Slug** | `loader` |
| **Версія (`module.json` на диску)** | `1.0.0` |
| **Версія (`registry/index.json`)** | `1.0.0` |
| **Категорія / Ядро** | `content` / `is_core=false` |
| **Режим виконання** | `plugin` |
| **Контракт платформи** | `panel-agent-api@1.0.0` |
| **Клас провайдера (застарілий маніфест)** | `Novus\Modules\Loader\ServiceProvider` |
| **Сумісність (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(застаріле поле PHP — фактичне середовище виконання Go `1.27`)* |
| **Встановлюється під час початкового налаштування** | `false`  |
| **Слот UI** | Бічна панель (`route: /loader`, `icon: download-cloud`, `order: 5`, `label: sidebar.loader`) |
| **Залежності** | Немає |
| **Артефакти релізу (`releases/loader/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Належність Go Control-Plane (`panel-core`)

- **Статус:** Відкладено до v1.1 (fail-closed у Go)
- **Go-домен(и):** Немає — навмисно відсутній у середовищі виконання Go `panel-core`
- **Зріз OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **0 шляхів**, **0 операцій**

## 3. Оголошені дозволи

- `platform.loader.read`
- `platform.loader.manage`

## 4. Перевірений перелік вихідних файлів

### `src/Backend/` (6 файлів)

- `Routes/api_loader.php`
- `Services/Loader/LoaderProjectService.php`
- `Services/Loader/LoaderShortlinkConfig.php`
- `Services/Loader/LoaderTranscodeService.php`
- `Services/Loader/SftpAccessService.php`
- `Services/Loader/ShortlinkService.php`

### `src/Frontend/` (3 файли)

- `Loader/routes.ts`
- `Loader/style.css`
- `Loader/views/LoaderIndex.vue`

### `database/` (0 файлів)

*(немає)*

### `tests/` (0 файлів)

*(немає)*

### `src/Agent/` (0 файлів)

*(немає)*

## 5. Активна матриця ендпоінтів OpenAPI 3.1

У `panel-core` `0.12.1-dev` для цього модуля немає активних HTTP-маршрутів Go (у `docs/openapi.yaml` вказано `paths: {}`).

## 6. Примітки щодо валідації та пакування

- Запустіть `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` із кореня репозиторію `modules`.
- Архіви релізів вимагають наявності `.tar.gz`, `.sha256` та RSA-SHA256 `.sig.json`, підписаних ключем із ID `sgc-novus-modules`, перед запуском суворої перевірки підписів (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Відомі застереження для цього модуля:

- Відкладено до v1.1 — нуль активних Go-маршрутів і нуль шляхів OpenAPI 3.1 (`paths: {}`).
- Застарілі PHP-файли в `src/Backend/` є невиконуваними довідковими артефактами.
