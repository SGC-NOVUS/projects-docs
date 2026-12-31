---
id: module-sgc-nova-technical-spec
cluster: novus-os
category: modules-modules-sgc-nova
order: 50
status: transitional
version: 1.1.1
title: Ассистент SGC N.O.V.A — техническая спецификация
description: "Проверенный контракт манифеста, принадлежность Go-домена, полный перечень файлов, карта эндпоинтов OpenAPI 3.1 и статус подписей релизов для модуля sgc-nova."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/modules
source_branch: main
source_path: modules/sgc-nova/docs/technical-spec.md
managed_by: sync_private_docs
---
# Ассистент SGC N.O.V.A — техническая спецификация

## 1. Соответствие манифеста и реестра

| Поле | Значение |
| --- | --- |
| **ID / Slug** | `sgc-nova` |
| **Версия (`module.json` на диске)** | `1.1.1` |
| **Версия (`registry/index.json`)** | `1.0.0` |
| **Категория / Ядро** | `ai` / `is_core=false` |
| **Режим выполнения** | `plugin` |
| **Контракт платформы** | `panel-agent-api@1.0.0` |
| **Класс провайдера (устаревший манифест)** | `Novus\Modules\SgcNova\Providers\SgcNovaServiceProvider` |
| **Совместимость (`module.json`)** | `panel >=2.0.0`, `node >=26.0`, `php >=8.5` *(устаревшее поле PHP — живой рантайм использует Go `1.27`)* |
| **Доступен при установке** | `false` |
| **Слот UI** | Виджет (`id: sgc-nova-assistant`, `icon: sparkles`) |
| **Зависимости** | `novus-id` (>=1.0.0) |
| **Артефакты релиза (`releases/sgc-nova/`)** | `1.0.0` (tar.gz, sha256, sig.json); `1.0.1` (без tar.gz, sig.json); `1.1.1` (tar.gz, sha256, sig.json) |

## 2. Принадлежность Go Control-Plane (`panel-core`)

- **Статус:** переходный (активный Go HTTPS-прокси · устаревшие PHP-обертки неисправны)
- **Go-домен(ы):** `internal/domains/runtime/delivery/http/phase13_handlers.go` (2 маршрута: `POST /api/v1/ai/nova/chat`, `POST /api/v1/ai/nova/gateway/chat`)
- **Срез OpenAPI 3.1:** [openapi.yaml](openapi.yaml) — **2 пути**, **2 операции**

## 3. Объявленные разрешения

- `ai:chat:invoke`
- `docs:catalog:read`

## 4. Проверенный перечень исходных файлов

### `src/Backend/` (16 файлов)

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

### `src/Frontend/` (2 файла)

- `Copilot/components/NovaWidget.vue`
- `Nova/components/NovaWidget.vue`

### `database/` (0 файлов)

*(отсутствуют)*

### `tests/` (0 файлов)

*(отсутствуют)*

### `src/Agent/` (0 файлов)

*(отсутствуют)*

## 5. Матрица активных эндпоинтов OpenAPI 3.1

| Метод(ы) | Путь | Описание |
| --- | --- | --- |
| `POST` | `/api/v1/ai/nova/chat` | POST /api/v1/ai/nova/chat |
| `POST` | `/api/v1/ai/nova/gateway/chat` | POST /api/v1/ai/nova/gateway/chat |

## 6. Примечания по валидации и упаковке

- Запустите `MODULES_REQUIRE_PLUGIN_MODE=1 MODULES_REQUIRE_ENGLISH_DOCS=1 node scripts/validate-modules.mjs` из корня репозитория `modules`.
- Архивы релизов требуют наличия `.tar.gz`, `.sha256` и `.sig.json` с подписью RSA-SHA256 и идентификатором ключа `sgc-novus-modules` перед запуском строгой проверки подписей (`MODULES_REQUIRE_PLUGIN_SIGNATURES=1`).
- Известные оговорки для этого модуля:

- Переходное состояние: 3 неисправные PHP-обертки с самоподключением (self-require) в `src/Backend/Modules/Nova/`, дублированный `NovaWidget.vue` (`Copilot/` и `Nova/`).
- Расхождение версий: `module.json` (`1.1.1`), `registry/index.json` (`1.0.0`), `modules/CHANGELOG.md` (`1.0.0`) и `releases/sgc-nova/1.1.1/` (подписанный `.sig.json` присутствует; осиротевший каталог `1.0.1/` удален).
- Разрешения используют синтаксис с двоеточием (`ai:chat:invoke`, `docs:catalog:read`).
