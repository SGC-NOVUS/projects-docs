---
id: knowledge-base-known-limitations
cluster: novus-os
category: panel-core-panel-core-knowledge-base
order: 40
status: active
version: 0.12.1-dev
title: Известные ограничения и статус функций
description: Подтверждённый кросс-проектный реестр отложенных модулей v1.1, заглушек, пробелов между UI и бэкендом, флагов, отключённых по умолчанию, устаревших данных реестра и технического долга во всех 5 репозиториях NOVUS-OS.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/knowledge-base/known-limitations.md
managed_by: sync_private_docs
---
# Известные ограничения и статус функций

В соответствии с ADR 0004 (Ground-Truth Documentation) этот реестр фиксирует каждую отложенную функцию, заглушку, пробел в UI, отключённый по умолчанию флаг, устаревший артефакт и подтверждённое расхождение между репозиториями по состоянию на `2026-12-31`.

## 1. Отложенные, частичные модули и заглушки

| Репозиторий | Компонент / путь | Статус | Точное подтверждённое поведение |
| --- | --- | --- | --- |
| `panel-core` | `Bots` (`/services/bots`, `/api/bots/telegram/*`) | **Отложено (v1.1)** | Исключён из встроенной Go-сборки (`__NOVUS_INCLUDE_V11_MODULES__ = false`), заблокирован в `audit-go-openapi -strict`, 0 путей OpenAPI |
| `panel-core` | `Loader Studio` (`/network/loader-studio`, `/api/loader/*`, `/api/agent/loader/transcode/report`) | **Отложено (v1.1)** | Исключён из встроенной Go-сборки, заблокирован в `audit-go-openapi -strict`, 0 путей OpenAPI |
| `panel-core` | `Matrices Editor` (`/matrices`, `/api/matrices*`) | **Отложено (v1.1)** | UI/API отложены и заблокированы в `audit-go-openapi -strict`; подписанный gRPC-интент агента **`matrix.deploy`** остаётся активным |
| `panel-core` | Автономный `/terminal` (`TerminalIndex.vue`) | **Только просмотрщик логов** | `buildSocketUrl()` возвращает `null` (`pty_instance_required`). Интерактивные PTY-оболочки работают внутри `/dockers/servers/:id` → **Консоль** (`InstanceConsole.vue`) |
| `panel-core` | `allowedPanelModules` (`security/delivery/http/handlers.go`) | **Исправлено** | `terminal` теперь сопоставляется с `platform.terminal.access` и `instance.console`, что соответствует `allowedIdentityModules` |
| `panel-core` | Роль `db_manager` (`0014`, `0042`) | **Ноль прямых выдач прав** | Предзаполняется только с наследованием `viewer` — администраторы должны явно назначить `platform.database.manage` / `backup.{export,restore}` |
| `panel-core` | `platform.registry.{read,admin}` (`0029`) | **Ноль прямых выдач прав** | Предзаполняются без строк в `role_permissions` — должны выдаваться явно |
| `panel-core` | Корневой редирект `novus-id` `GET /` | **Жёстко заданное значение по умолчанию** | Перенаправляет на `NOVUS_ID_PUBLIC_SITE` (по умолчанию указывает на домен проекта, если переменная не задана) — переопределите в `/etc/novus/secrets/novus-id.env` |
| `modules` | Плагин `service-desk` | **Заглушка** | 0 фронтенд-файлов, 0 контроллеров, 0 маршрутов; панель использует встроенный Go-домен `ims` (плюс `POST /api/ims/service-desk/archive`) |
| `modules` | Плагин `oim-iam` | **Только бэкенд в `modules`** | `src/Frontend/Oim/style.css` — заглушка-комментарий длиной 49 байт; `src/Backend/Modules/SecurityIAM/` дублирует 85+ маршрутов, не относящихся к IAM; рабочий UI находится в разделах Users/Security в `panel-core` |
| `modules` | Плагин `sgc-nova` | **Переходное состояние** | Go проксирует `/api/v1/ai/nova/{chat,gateway/chat}` (fail-closed `503 nova_not_configured`, без SSE). Устаревший `Modules/Nova/` содержит **3 сломанные PHP-прокладки с самоподключением**; `NovaWidget.vue` продублирован в `Copilot/` и `Nova/`; `/api/v1/copilot/chat` отсутствует |
| `agent-core` | gRPC-сервис `NovusFileSystem` | **Реализован 1 из 6 RPC** | Зарегистрирован и объявляется в health-проверке, но работает только `ReadFileStream`; остальные 5 RPC возвращают `Unimplemented` — используйте `NovusRuntimeSurface.Vfs*` |
| `agent-core` | RPC `NetworkRemediate*` | **Только предпросмотр** | Следуйте `agent-core/docs/NETWORK_GUEST_REMEDIATION_RUNBOOK.md` |
| `agent-core` | SSH-прослушиватель (`:2022`) | **Только SFTP** | Интерактивная SSH-оболочка и `exec` не обрабатываются |
| `installer` | Шаг 16 (восстановление, интеграции, вход безопасности, Cloudflare KMS) | **Недоступен в режиме Go** | Вызывает удалённый PHP-хелпер (`legacy_php_bootstrap_removed`) |
| `installer` | Аппаратное запечатывание TPM2 (`tier3_tpm2_hardware_sealing`) | **Не реализовано** | Логика запечатывания TPM2 отсутствует |
| `installer` | Автономный / безголовый CLI, удаление и обновление | **Не реализовано** | Доступен только интерактивный веб-мастер (`--listen`, `--dev`, `--dry-run`, `--version`) |

## 2. Отключено по умолчанию

| Компонент | Переменная(ы) | По умолчанию | Эффект |
| --- | --- | --- | --- |
| `agent-core` | 8 × `NOVUS_AGENT_INSTANCE_TRANSFER_*_ENABLED` | `false` | Этапы межузлового переноса отключены |
| `panel-core` | `NOVUS_INSTANCE_TRANSFER_*_ENABLED` | `false` | Подготовка/активация/мост/возврат при переносе отключены |
| `panel-core` / `agent-core` | `NOVUS_LICENSE_ENFORCEMENT` | `off` | Проверка лицензий Ed25519 отключена |
| `agent-core` | `NOVUS_AGENT_UPLOAD_*` (4 переменные) | не задано | Выделенная потоковая HTTPS-загрузка VFS отключена, пока не заданы все 4 переменные |
| `panel-core` | `NOVUS_NETWORK_CYCLE_AGENT_IDS` | пусто | Воркер биллинга WAN `runNetworkCycles` отключён |
| `novus-id` | `NOVUS_ID_REGISTRATION_ENABLED` | `false` | Самостоятельная регистрация на `/register` отключена |
| `panel-core` | `ai.nova_endpoint` / `ai.nova_api_key` | не задано | `/api/v1/ai/nova/*` возвращает `503 nova_not_configured` |

## 3. Подтверждённый инженерный и пакетный технический долг между репозиториями

- **Несовпадение идентификаторов тем (добавлены CSS-алиасы):** `themeCatalog.js`, `ThemeEngine.js`, `branding/application/service.go` и миграция `0003` хранят `neon_blue` / `midnight`, тогда как `resources/css/themes.css` теперь определяет алиасы как для `neon-blue`/`neon_blue`, так и для `nebula`/`midnight` (тёмной и светлой), чтобы предотвратить визуальные расхождения без поломки существующих баз данных или ключей i18n. Канонизация ID в БД/i18n остаётся опциональной задачей будущей очистки.
- **Несовпадение HTTP-порта панели по умолчанию:** `config.go` (`:8081`), `deploy/templates/novus-panel.production.env.example` (`127.0.0.1:18080`) и `novus-installer` (`127.0.0.1:18087`).
- **Устаревший реестр модулей (`modules/registry/index.json`, `2026-11-07`):**
  - Указывает `version: "1.0.0"` для всех 20 модулей (на диске находятся `backups`/`files`/`novus-id`/`settings` `1.1.0`, `sgc-nova` `1.1.1`, `services`/`websites` `1.2.0`).
  - Устаревший `slots.sidebar.order`: `ims` (`2` в реестре против `1` на диске, что конфликтует с `monitoring: 2`), `service-desk` (`1` против `17`).
  - Устаревший `install_requirements` для `websites` (`["nginx", "certbot", "php-fpm"]` против `["nginx", "php-fpm"]`).
  - Отсутствует `.sig.json` в архивах `1.1.0`/`1.2.0` для `backups`, `files`, `novus-id`, `settings` и `websites` (требуется запуск CI `package-module.yml` с `MODULE_SIGNING_PRIVATE_KEY`, а затем `build-registry.yml`; осиротевший каталог `releases/sgc-nova/1.0.1/` удалён).
  - Устаревшие метаданные `"php": ">=8.5"` сохраняются во всех 20 файлах `module.json`.
  - Расхождение версий `modules/overview` (`1.0.0` в манифесте против `1.1.0` в корневом changelog против `1.1.1` в changelog модуля); `modules/services` содержит дублирующийся вложенный каталог `components/components/`; `modules/novus-id` содержит вложенный манифест `0.1.0` и дублирующиеся компоненты Vue.
- **Технический долг по усилению защиты установщика:** `novus-installer` не проверяет контрольные суммы SHA-256 загружаемых бинарных файлов `novus-panel` / `novus-agent`, работает по открытому HTTP с cookie без флага `Secure`, проверяет при preflight только порты `80`/`443` и загружает Vue/xterm из публичных CDN.
- **Остаточный PHP-инструментарий и юридические заглушки:** в корне `panel-core` остаются неиспользуемые `composer.json`/`artisan`/`phpstan.neon`/`phpunit.xml`, устаревшие `tools/quality/run_fast_gates.sh`, `tools/audit/services_inventory.php` и черновые русскоязычные файлы `docs/legal/*`, ожидающие юридической проверки и многоязычной публикации.
- **Дублирование префикса миграций:** два идемпотентных файла разделяют префикс `0024_` в `database/migrations_pg/` (`0024_novus_os_vfs_upload_sessions_pg18.sql`, `0024_panel_backup_artifacts_pg18.sql`).
