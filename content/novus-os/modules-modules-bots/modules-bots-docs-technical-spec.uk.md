---
id: module-bots-technical-spec
cluster: novus-os
category: modules-modules-bots
order: 50
status: deferred-v1.1
version: 1.0.0
title: "Платформа ботів Telegram — Технічна специфікація"
description: "Перевірений контракт маніфесту, належність до Go-домену, повний перелік файлів, карта кінцевих точок OpenAPI 3.1 та статус підпису релізу для модуля bots."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/bots/docs/technical-spec.md
managed_by: sync_private_docs
---
# Платформа ботів Telegram — Технічна специфікація

## 1. Відповідність маніфесту та реєстру

| Поле | Значення |
| --- | --- |
| **ID / Slug** | `bots` |
| **Версія (`module.json` на диску)** | `1.0.0` |
| **Версія (`registry/index.json`)** | `1.0.0` |
| **Категорія / Ядро** | `automation` / `is_core=false` |
| **Режим виконання** | `plugin` |
| **Контракт платформи** | `panel-agent-api@1.0.0` |
| **Клас провайдера (застарілий маніфест)** | `Novus\Modules\Bots\ServiceProvider` |
| **Сумісність (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(застаріле поле PHP — робоче середовище виконується на Go `1.27`)* |
| **Встановлюється під час початкового налаштування** | `false` |
| **Слот інтерфейсу** | Бічна панель (`route: /bots`, `icon: bot`, `order: 6`, `label: sidebar.bots`) |
| **Залежності** | Відсутні |
| **Артефакти релізу (`releases/bots/`)** | `1.0.0` (tar.gz, sha256, sig.json) |

## 2. Належність до Go Control-Plane (`panel-core`)

- **Статус:** Відкладено до v1.1 (fail-closed у Go)
- **Go-домен(и):** Відсутні — навмисно не включені до середовища виконання Go `panel-core`
- **Зріз OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **0 шляхів**, **0 операцій**

## 3. Оголошені дозволи

- `platform.bots.read`
- `platform.bots.manage`

## 4. Перевірений перелік вихідних файлів

### `src/Backend/` (4 файли)

- `Controllers/BotsController.php`
- `Providers/platform_bots_runtime_http.php`
- `Routes/api_bots.php`
- `Services/Bots/TelegramBotApiService.php`

### `src/Frontend/` (9 файлів)

- `Bots/routes.ts`
- `Bots/style.css`
- `Bots/components/BotsPaymentTelemetryChart.vue`
- `Bots/components/botsModel.js`
- `Bots/components/useBotsContext.js`
- `Bots/components/useTelegramApi.js`
- `Bots/components/useTelegramPayments.js`
- `Bots/views/BotsIndex.vue`
- `Bots/views/BotsPanelFeatureModule.vue`

### `database/` (0 файлів)

*(відсутні)*

### `tests/` (0 файлів)

*(відсутні)*

### `src/Agent/` (0 файлів)

*(відсутні)*

## 5. Матриця активних кінцевих точок OpenAPI 3.1

У `panel-core` `0.12.1-dev` відсутні активні HTTP-маршрути Go для цього модуля (`docs/openapi.yaml` містить `paths: {}`).

## 6. Примітки щодо перевірки та пакування

- Запустіть `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` із кореня репозиторію `modules`.
- Для релізних архівів потрібні файли `.tar.gz`, `.sha256` і `.sig.json` із підписом RSA-SHA256 (ідентифікатор ключа `sgc-novus-modules`) перед запуском суворої перевірки підписів (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Відомі обмеження для цього модуля:

- Відкладено до v1.1 — нуль активних маршрутів Go та нуль шляхів OpenAPI 3.1 (`paths: {}`).
- Невикористана застаріла залежність `grammy` залишається в `panel-core/package.json` до завершення очищення.
- Застарілі PHP-файли в `src/Backend/` наведені лише для довідки й не виконуються `novus-panel`.
