---
id: module-sgc-nova-technical-spec
cluster: novus-os
category: modules-modules-sgc-nova
order: 50
status: transitional
version: 1.1.1
title: Асистент SGC N.O.V.A — технічна специфікація
description: "Перевірений контракт маніфесту, належність Go-домену, повний перелік файлів, карта ендпоінтів OpenAPI 3.1 та статус підписів релізів для модуля sgc-nova."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/sgc-nova/docs/technical-spec.md
managed_by: sync_private_docs
---
# Асистент SGC N.O.V.A — технічна специфікація

## 1. Відповідність маніфесту та реєстру

| Поле | Значення |
| --- | --- |
| **ID / Slug** | `sgc-nova` |
| **Версія (`module.json` на диску)** | `1.1.1` |
| **Версія (`registry/index.json`)** | `1.0.0` |
| **Категорія / Ядро** | `ai` / `is_core=false` |
| **Режим виконання** | `plugin` |
| **Контракт платформи** | `panel-agent-api@1.0.0` |
| **Клас провайдера (застарілий маніфест)** | `Novus\Modules\SgcNova\Providers\SgcNovaServiceProvider` |
| **Сумісність (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(застаріле поле PHP — живий рантайм використовує Go `1.27`)* |
| **Доступний під час встановлення** | `false` |
| **Слот UI** | Віджет (`id: sgc-nova-assistant`, `icon: sparkles`) |
| **Залежності** | `novus-id` (>=1.0.0) |
| **Артефакти релізу (`releases/sgc-nova/`)** | `1.0.0` (tar.gz, sha256, sig.json); `1.0.1` (без tar.gz, sig.json); `1.1.1` (tar.gz, sha256, sig.json) |

## 2. Належність Go Control-Plane (`panel-core`)

- **Статус:** перехідний (активний Go HTTPS-проксі · застарілі PHP-обгортки несправні)
- **Go-домен(и):** `internal/domains/runtime/delivery/http/phase13_handlers.go` (2 маршрути: `POST /api/v1/ai/nova/chat`, `POST /api/v1/ai/nova/gateway/chat`)
- **Зріз OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **2 шляхи**, **2 операції**

## 3. Оголошені дозволи

- `ai:chat:invoke`
- `docs:catalog:read`

## 4. Перевірений перелік вихідних файлів

### `src/Backend/` (16 файлів)

- `Config/copilot.php`
- `Config/nova.php`
- `Modules/Copilot/Http/controllers.php`
- `Modules/Copilot/Http/Controllers/AssistantController.php`
- `Modules/Copilot/Providers/copilot_core.php`
- `Modules/Copilot/Routes/api.php`
- `Modules/Copilot/Services/AzureAssistantService.php`
- `Modules/Copilot/Services/NovaRuntimeSecretsService.php`
- `Modules/Copilot/Services/runtime_services.php`
- `Modules/Nova/Http/controllers.php`
- `Modules/Nova/Http/Controllers/AssistantController.php`
- `Modules/Nova/Providers/nova_core.php`
- `Modules/Nova/Routes/api.php`
- `Modules/Nova/Services/AzureAssistantService.php`
- `Modules/Nova/Services/NovaRuntimeSecretsService.php`
- `Modules/Nova/Services/runtime_services.php`

### `src/Frontend/` (2 файли)

- `Copilot/components/NovaWidget.vue`
- `Nova/components/NovaWidget.vue`

### `database/` (0 файлів)

*(відсутні)*

### `tests/` (0 файлів)

*(відсутні)*

### `src/Agent/` (0 файлів)

*(відсутні)*

## 5. Матриця активних ендпоінтів OpenAPI 3.1

| Метод(и) | Шлях | Опис |
| --- | --- | --- |
| `POST` | `/api/v1/ai/nova/chat` | POST /api/v1/ai/nova/chat |
| `POST` | `/api/v1/ai/nova/gateway/chat` | POST /api/v1/ai/nova/gateway/chat |

## 6. Примітки щодо валідації та пакування

- Запустіть `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` із кореня репозиторію `modules`.
- Архіви релізів потребують наявності `.tar.gz`, `.sha256` та `.sig.json` із підписом RSA-SHA256 та ідентифікатором ключа `sgc-novus-modules` перед запуском суворої перевірки підписів (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Відомі застереження для цього модуля:

- Перехідний стан: 3 несправні PHP-обгортки із самопідключенням (self-require) у `src/Backend/Modules/Nova/`, дубльований `NovaWidget.vue` (`Copilot/` і `Nova/`).
- Розбіжність версій: `module.json` (`1.1.1`), `registry/index.json` (`1.0.0`), `modules/CHANGELOG.md` (`1.0.0`) та `releases/sgc-nova/1.1.1/` (підписаний `.sig.json` наявний; осиротілий каталог `1.0.1/` видалено).
- Дозволи використовують синтаксис із двокрапкою (`ai:chat:invoke`, `docs:catalog:read`).
