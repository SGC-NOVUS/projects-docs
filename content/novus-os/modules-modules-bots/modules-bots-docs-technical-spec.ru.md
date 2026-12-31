---
id: module-bots-technical-spec
cluster: novus-os
category: modules-modules-bots
order: 50
status: deferred-v1.1
version: 1.0.0
title: "Платформа ботов Telegram — Техническая спецификация"
description: "Проверенный контракт манифеста, принадлежность к Go-домену, полный реестр файлов, карта конечных точек OpenAPI 3.1 и статус подписи релиза для модуля bots."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/bots/docs/technical-spec.md
managed_by: sync_private_docs
---
# Платформа ботов Telegram — Техническая спецификация

## 1. Соответствие манифеста и реестра

| Поле | Значение |
| --- | --- |
| **ID / Slug** | `bots` |
| **Версия (`module.json` на диске)** | `1.0.0` |
| **Версия (`registry/index.json`)** | `1.0.0` |
| **Категория / Ядро** | `automation` / `is_core=false` |
| **Режим выполнения** | `plugin` |
| **Контракт платформы** | `panel-agent-api@1.0.0` |
| **Класс провайдера (устаревший манифест)** | `Novus\Modules\Bots\ServiceProvider` |
| **Совместимость (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(устаревшее поле PHP — рабочая среда выполняется на Go `1.27`)* |
| **Устанавливается при первичном запуске** | `false` |
| **Слот интерфейса** | Боковая панель (`route: /bots`, `icon: bot`, `order: 6`, `label: sidebar.bots`) |
| **Зависимости** | Отсутствуют |
| **Артефакты релиза (`releases/bots/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Принадлежность к Go Control-Plane (`panel-core`)

- **Статус:** Отложено до v1.1 (fail-closed в Go)
- **Go-домен(ы):** Отсутствуют — намеренно не включены в среду выполнения Go `panel-core`
- **Срез OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **0 путей**, **0 операций**

## 3. Объявленные разрешения

- `platform.bots.read`
- `platform.bots.manage`

## 4. Проверенный реестр исходных файлов

### `src/Backend/` (4 файла)

- `Controllers/BotsController.php`
- `Providers/platform_bots_runtime_http.php`
- `Routes/api_bots.php`
- `Services/Bots/TelegramBotApiService.php`

### `src/Frontend/` (9 файлов)

- `Bots/routes.ts`
- `Bots/style.css`
- `Bots/components/BotsPaymentTelemetryChart.vue`
- `Bots/components/botsModel.js`
- `Bots/components/useBotsContext.js`
- `Bots/components/useTelegramApi.js`
- `Bots/components/useTelegramPayments.js`
- `Bots/views/BotsIndex.vue`
- `Bots/views/BotsPanelFeatureModule.vue`

### `database/` (0 файлов)

*(отсутствуют)*

### `tests/` (0 файлов)

*(отсутствуют)*

### `src/Agent/` (0 файлов)

*(отсутствуют)*

## 5. Матрица активных конечных точек OpenAPI 3.1

В `panel-core` `0.12.1-dev` отсутствуют активные HTTP-маршруты Go для этого модуля (`docs/openapi.yaml` содержит `paths: {}`).

## 6. Примечания по проверке и упаковке

- Запустите `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` из корня репозитория `modules`.
- Для релизных архивов требуются файлы `.tar.gz`, `.sha256` и `.sig.json` с подписью RSA-SHA256 (идентификатор ключа `sgc-novus-modules`) перед запуском строгой проверки подписей (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Известные ограничения для этого модуля:

- Отложено до v1.1 — ноль активных маршрутов Go и ноль путей OpenAPI 3.1 (`paths: {}`).
- Неиспользуемая устаревшая зависимость `grammy` остается в `panel-core/package.json` до завершения очистки.
- Устаревшие PHP-файлы в `src/Backend/` приведены только для справки и не выполняются `novus-panel`.
