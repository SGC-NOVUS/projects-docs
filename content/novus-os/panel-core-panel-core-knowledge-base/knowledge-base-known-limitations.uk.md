---
id: knowledge-base-known-limitations
cluster: novus-os
category: panel-core-panel-core-knowledge-base
order: 40
status: active
version: 0.12.1-dev
title: Відомі обмеження та статус функцій
description: Підтверджений кроспроєктний реєстр відкладених модулів v1.1, заглушок, прогалин між UI та бекендом, прапорців, вимкнених за замовчуванням, застарілих даних реєстру та технічного боргу в усіх 5 репозиторіях NOVUS-OS.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/knowledge-base/known-limitations.md
managed_by: sync_private_docs
---
# Відомі обмеження та статус функцій

Відповідно до ADR 0004 (Ground-Truth Documentation) цей реєстр фіксує кожну відкладену функцію, заглушку, прогалину в UI, вимкнений за замовчуванням прапорець, застарілий артефакт і підтверджену розбіжність між репозиторіями станом на `2026-12-31`.

## 1. Відкладені, часткові модулі та заглушки

| Репозиторій | Компонент / шлях | Статус | Точна підтверджена поведінка |
| --- | --- | --- | --- |
| `panel-core` | `Bots` (`/services/bots`, `/api/bots/telegram/*`) | **Відкладено (v1.1)** | Виключено з вбудованої Go-збірки (`__NOVUS_INCLUDE_V11_MODULES__ = false`), заблоковано в `audit-go-openapi -strict`, 0 шляхів OpenAPI |
| `panel-core` | `Loader Studio` (`/network/loader-studio`, `/api/loader/*`, `/api/agent/loader/transcode/report`) | **Відкладено (v1.1)** | Виключено з вбудованої Go-збірки, заблоковано в `audit-go-openapi -strict`, 0 шляхів OpenAPI |
| `panel-core` | `Matrices Editor` (`/matrices`, `/api/matrices*`) | **Відкладено (v1.1)** | UI/API відкладено та заблоковано в `audit-go-openapi -strict`; підписаний gRPC-інтент агента **`matrix.deploy`** залишається активним |
| `panel-core` | Автономний `/terminal` (`TerminalIndex.vue`) | **Лише переглядач логів** | `buildSocketUrl()` повертає `null` (`pty_instance_required`). Інтерактивні PTY-оболонки працюють усередині `/dockers/servers/:id` → **Консоль** (`InstanceConsole.vue`) |
| `panel-core` | `allowedPanelModules` (`security/delivery/http/handlers.go`) | **Виправлено** | `terminal` тепер зіставляється з `platform.terminal.access` і `instance.console`, що відповідає `allowedIdentityModules` |
| `panel-core` | Роль `db_manager` (`0014`, `0042`) | **Жодних прямих надань прав** | Попередньо заповнюється лише з успадкуванням `viewer` — адміністратори мають явно призначити `platform.database.manage` / `backup.{export,restore}` |
| `panel-core` | `platform.registry.{read,admin}` (`0029`) | **Жодних прямих надань прав** | Попередньо заповнюються без рядків у `role_permissions` — мають надаватися явно |
| `panel-core` | Коренева переадресація `novus-id` `GET /` | **Жорстко задане значення за замовчуванням** | Переадресовує на `NOVUS_ID_PUBLIC_SITE` (за замовчуванням вказує на домен проєкту, якщо змінну не задано) — перевизначте в `/etc/novus/secrets/novus-id.env` |
| `modules` | Плагін `service-desk` | **Заглушка** | 0 фронтенд-файлів, 0 контролерів, 0 маршрутів; панель використовує вбудований Go-домен `ims` (плюс `POST /api/ims/service-desk/archive`) |
| `modules` | Плагін `oim-iam` | **Лише бекенд у `modules`** | `src/Frontend/Oim/style.css` — заглушка-коментар завдовжки 49 байтів; `src/Backend/Modules/SecurityIAM/` дублює 85+ маршрутів, що не стосуються IAM; робочий UI міститься в розділах Users/Security у `panel-core` |
| `modules` | Плагін `sgc-nova` | **Перехідний стан** | Go проксує `/api/v1/ai/nova/{chat,gateway/chat}` (fail-closed `503 nova_not_configured`, без SSE). Застарілий `Modules/Nova/` містить **3 несправні PHP-прокладки із самопідключенням**; `NovaWidget.vue` продубльовано в `Copilot/` і `Nova/`; `/api/v1/copilot/chat` відсутній |
| `agent-core` | gRPC-сервіс `NovusFileSystem` | **Реалізовано 1 із 6 RPC** | Зареєстрований та оголошується у health-перевірці, але працює лише `ReadFileStream`; решта 5 RPC повертають `Unimplemented` — використовуйте `NovusRuntimeSurface.Vfs*` |
| `agent-core` | RPC `NetworkRemediate*` | **Лише попередній перегляд** | Дотримуйтеся `agent-core/docs/NETWORK_GUEST_REMEDIATION_RUNBOOK.md` |
| `agent-core` | SSH-слухач (`:2022`) | **Лише SFTP** | Інтерактивна SSH-оболонка та `exec` не обробляються |
| `installer` | Крок 16 (відновлення, інтеграції, вхід безпеки, Cloudflare KMS) | **Недоступний у режимі Go** | Викликає видалений PHP-хелпер (`legacy_php_bootstrap_removed`) |
| `installer` | Апаратне запечатування TPM2 (`tier3_tpm2_hardware_sealing`) | **Не реалізовано** | Логіка запечатування TPM2 відсутня |
| `installer` | Автономний / безголовий CLI, видалення та оновлення | **Не реалізовано** | Доступний лише інтерактивний вебмайстер (`--listen`, `--dev`, `--dry-run`, `--version`) |

## 2. Вимкнено за замовчуванням

| Компонент | Змінна(і) | За замовчуванням | Ефект |
| --- | --- | --- | --- |
| `agent-core` | 8 × `NOVUS_AGENT_INSTANCE_TRANSFER_*_ENABLED` | `false` | Етапи міжвузлового перенесення вимкнено |
| `panel-core` | `NOVUS_INSTANCE_TRANSFER_*_ENABLED` | `false` | Підготовку/активацію/міст/повернення під час перенесення вимкнено |
| `panel-core` / `agent-core` | `NOVUS_LICENSE_ENFORCEMENT` | `off` | Перевірку ліцензій Ed25519 вимкнено |
| `agent-core` | `NOVUS_AGENT_UPLOAD_*` (4 змінні) | не задано | Виділене потокове HTTPS-завантаження VFS вимкнено, доки не задано всі 4 змінні |
| `panel-core` | `NOVUS_NETWORK_CYCLE_AGENT_IDS` | порожньо | Воркер білінгу WAN `runNetworkCycles` вимкнено |
| `novus-id` | `NOVUS_ID_REGISTRATION_ENABLED` | `false` | Самостійну реєстрацію на `/register` вимкнено |
| `panel-core` | `ai.nova_endpoint` / `ai.nova_api_key` | не задано | `/api/v1/ai/nova/*` повертає `503 nova_not_configured` |

## 3. Підтверджений інженерний та пакетний технічний борг між репозиторіями

- **Невідповідність ідентифікаторів тем (додано CSS-аліаси):** `themeCatalog.js`, `ThemeEngine.js`, `branding/application/service.go` і міграція `0003` зберігають `neon_blue` / `midnight`, тоді як `resources/css/themes.css` тепер визначає аліаси як для `neon-blue`/`neon_blue`, так і для `nebula`/`midnight` (темної та світлої), щоб запобігти візуальним розбіжностям без порушення роботи наявних баз даних чи ключів i18n. Канонізація ID у БД/i18n залишається опціональним завданням майбутнього очищення.
- **Невідповідність HTTP-порту панелі за замовчуванням:** `config.go` (`:8081`), `deploy/templates/novus-panel.production.env.example` (`127.0.0.1:18080`) і `novus-installer` (`127.0.0.1:18087`).
- **Застарілий реєстр модулів (`modules/registry/index.json`, `2026-11-07`):**
  - Вказує `version: "1.0.0"` для всіх 20 модулів (на диску містяться `backups`/`files`/`novus-id`/`settings` `1.1.0`, `sgc-nova` `1.1.1`, `services`/`websites` `1.2.0`).
  - Застарілий `slots.sidebar.order`: `ims` (`2` у реєстрі проти `1` на диску, що конфліктує з `monitoring: 2`), `service-desk` (`1` проти `17`).
  - Застарілий `install_requirements` для `websites` (`["nginx", "certbot", "php-fpm"]` проти `["nginx", "php-fpm"]`).
  - Відсутній `.sig.json` в архівах `1.1.0`/`1.2.0` для `backups`, `files`, `novus-id`, `settings` і `websites` (потрібен запуск CI `package-module.yml` із `MODULE_SIGNING_PRIVATE_KEY`, а потім `build-registry.yml`; осиротілий каталог `releases/sgc-nova/1.0.1/` видалено).
  - Застарілі метадані `"php": ">=8.5"` залишаються в усіх 20 файлах `module.json`.
  - Розбіжність версій `modules/overview` (`1.0.0` у маніфесті проти `1.1.0` у кореневому changelog проти `1.1.1` у changelog модуля); `modules/services` містить дубльований вкладений каталог `components/components/`; `modules/novus-id` містить вкладений маніфест `0.1.0` і дубльовані компоненти Vue.
- **Технічний борг із посилення захисту інсталятора:** `novus-installer` не перевіряє контрольні суми SHA-256 завантажуваних бінарних файлів `novus-panel` / `novus-agent`, працює через відкритий HTTP із cookie без прапорця `Secure`, перевіряє під час preflight лише порти `80`/`443` і завантажує Vue/xterm із публічних CDN.
- **Залишковий PHP-інструментарій і юридичні заглушки:** у корені `panel-core` залишаються невикористовувані `composer.json`/`artisan`/`phpstan.neon`/`phpunit.xml`, застарілі `tools/quality/run_fast_gates.sh`, `tools/audit/services_inventory.php` та чернетки російськомовних файлів `docs/legal/*`, що очікують на юридичну перевірку та багатомовну публікацію.
- **Дублювання префікса міграцій:** два ідемпотентні файли мають спільний префікс `0024_` у `database/migrations_pg/` (`0024_novus_os_vfs_upload_sessions_pg18.sql`, `0024_panel_backup_artifacts_pg18.sql`).
