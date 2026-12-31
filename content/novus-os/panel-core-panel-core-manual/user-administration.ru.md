---
id: user-administration
cluster: novus-os
category: panel-core-panel-core-manual
order: 70
status: active
version: 0.12.1-dev
title: "Руководство по системе и администрированию"
description: "Полное руководство администратора по разделам «Пользователи и IAM» (/users), «Планировщик и Script Hub» (/scheduler), 9 вкладкам «Настроек» включая номенклатуру и SSO/внешний OIDC (/settings), Security Hub UFW/Fail2Ban/SSH (/security), а также поведению отдельного экрана /terminal."
last_updated: '2026-12-31'
source_locale: en
locale: ru
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/user/administration.md
managed_by: sync_private_docs
translation_status: translated
---
# Руководство по системе и администрированию

Охватывает группы бокового меню **«Система»** и **«Администрирование»**: **Пользователи и IAM (`/users`)**, **Планировщик (`/scheduler`)**, **Настройки (`/settings`)**, **Безопасность (`/security`)** и **Терминал (`/terminal`)**.

---

## 1. Пользователи и IAM (`/users`, `UsersPanelFeatureModule.vue`)

Требует разрешений `access.identity.read` / `access.identity.manage` / `access.user.manage` (и `iam.role.manage` для ролей и групп политик).

### Разделы
1. **Каталог пользователей:** создание (`users-create-modal`, поле `email` проверяется как `type="email"`), приглашение, обновление, удаление, назначение роли (`users-role-modal`), переключение статуса активен/приостановлен, сброс MFA/TOTP, просмотр и отзыв сессий (`revoke`, `revoke-all`), имперсонация (с записью в аудит) и просмотр боковой панели деталей (`users-detail-drawer`).
2. **Очередь рассмотрения заявок на доступ:** фильтрация по `all` / `pending` / `provisioned` / `denied`; одобрение или отклонение запросов, отправленных из `/profile` (`users-review-decision`).
3. **Матрица ролей и разрешений IAM (`users-role-editor`):** создание/редактирование пользовательских ролей и переключение разрешений. **Все 7 предустановленных системных ролей доступны только для чтения** (`iam_system_role_protected`). Помните, что роль `db_manager` создаётся без прямых прав на базы данных в миграциях `0014`/`0042` — при необходимости назначайте их явно.
4. **Динамические группы политик OIM (`users-policy-group-editor`):** приоритет **`0..9999`**, переключение привязок ролей и политик, условные белые списки IP-адресов и правила пошагового подтверждения MFA (step-up).
5. **Правила доступа VFS:** ограничение путей файловой системы по `subject_type` (`user`\|`role`), `subject_id`, `agent_id` (UUID или `*`), `path_prefix`, `mode` (`ro`\|`rw`) и `label` (`/api/iam/vfs-rules*`).

### Поддерживающие эндпоинты
- `/api/users` (+ `/create`, `/update`, `/delete`, `/invite`, `/role`, `/set-role`, `/toggle`, `/reset-mfa`, `/sessions`, `/session/revoke`, `/sessions/revoke`, `/sessions/revoke-all`, `/impersonate`, `/orders/create`, `/orders/{mode}`)
- `/api/iam/{overview,roles,permissions,role/*,policy-groups,policy-group/*,vfs-rules,vfs-rules/create,vfs-rules/delete}`

---

## 2. Планировщик и Script Hub (`/scheduler`, `SchedulerIndex.vue`)

Непрерывно вычисляется компонентом **`automatic_scheduler`** (`novus-panel`) и отправляется через `panel_command_worker` в `novus-agent` (`scheduler.task.execute`). Проверяется по лицензии через `VerifyLicense`, когда задано `NOVUS_LICENSE_ENFORCEMENT=on`.

### Вкладки и модальные окна
- **Вкладки:** `system` · `user`.
- **`scheduler-task-modal`:** `task_type`, `name`, `node_agent_id`, `action`, `target`, `args_text`, `script_ref`, `script_source`, `url`, `method`, `headers_json`, `body`, `preflight_json`, `cloud_sync`, `is_active`, **`timeout_sec`** (`1..120`).
  - **Поля и диапазоны расписания:** `mode`, `time` (`type="time"`), `anchor_date` (`type="date"`), `at` (`type="datetime-local"`), **`minute`** (`0..59`), **`day`** (`1..31`), `weekday`, **`interval`** (`1..365` дней / `1..1440` мин / `1..3600` сек в зависимости от режима).
- **`scheduler-script-hub` и `scheduler-script-preview`:** создание, чтение, редактирование, предпросмотр и удаление повторно используемых скриптов (`slug`, `name`, `description`, `content`).

### Поддерживающие эндпоинты
`/api/scheduler/{list,types,add,update,remove,run,run-due,history,preview,script-hub,script/read,script/save,script/delete}`.

> **Распространённая ошибка:** `scheduler_agent_contract_missing` — убедитесь, что на целевом `novus-agent` настроены `NOVUS_AGENT_PANEL_URL` и общий секрет/токен.

---

## 3. Настройки (`/settings`, `SettingsPanelFeatureModule.vue`)

### Активные вкладки и ключевые модальные окна
Основные вкладки в разделе «Настройки»: **`core`**, **`appearance`**, **`nomenclature`**, **`integrations`**, **`notifications`**, **`security`**, **`sso`** *(плюс встроенные вкладки `users` и `nodes` при соответствующей маршрутизации; файл `SettingsResourcePoolsTab.vue` существует на диске, но исключён из `primaryTabs` вместе с `users`/`nodes`)*.

Глобальные оверлеи:
- **`settings-kv-editor`** — редактор необработанных пар категория/ключ/значение (флажок, число `1..65535`, URL, пароль, описание)
- **Редактор Integration Hub** — динамическая форма провайдера (`smtp_port` `1..65535`, зашифрованные поля паролей, канонический OAuth redirect URI только для чтения для `discord`, `google`, `github`, `steam`, `telegram`, `microsoft`)
- **`settings-delete-modal`** — требует ввести **точное имя ключа**, прежде чем станет доступна кнопка «Удалить»
- **Зашифрованный экспорт / импорт JSON** — файл `.json` + подтверждение парольной фразы + проверка Step-Up TOTP

### Точная конфигурация и границы валидации по вкладкам

| Вкладка | Ключевые параметры и точные диапазоны клиентской валидации |
| --- | --- |
| **`core`** (`SettingsCoreTab.vue`) | **`panel_port`** (`1..65535`), **`session_timeout`** (`5..10080` мин), **`agent_request_timeout`** (`3..120` с), **`agent_connection_timeout`** (`1..60` с), **`prune_logs_age`** (`1..365` дней), резервный URL публичной документации (`https://docs.domain.com`) |
| **`appearance`** (`SettingsAppearanceTab.vue`) | Название панели, шаблон заголовка вкладки браузера, загрузка логотипа (ограничение Nginx **`3 MiB`** на `/api/branding/upload`), очистка логотипа, светлая/тёмная тема + 4 варианта оформления *(в CSS псевдонимы поддерживаются для пар `neon_blue`/`neon-blue` и `midnight`/`nebula`)* |
| **`nomenclature`** (`SettingsNomenclatureTab.vue`) | Двухуровневые идентификаторы: неизменяемый внутренний **UUIDv7** + монотонные публичные префиксы (`NID-`, `NOD-`, `NGP-`, `SVC-`, `WEB-`, `GRP-`, `SES-`, `TRX-`, `TCK-`, `MSG-`, `AUD-`, `MTX-`, `DOC-`). Общий и индивидуальный режимы счётчиков! **`edit_name`** (`required`, `maxlength=191`), **`edit_prefix`** (`maxlength=32`), **`edit_description`** (`maxlength=255`), **`edit_format_pattern`** (`maxlength=191`), **`edit_pad_length`** (`1..20`), **`edit_min_step`/`edit_max_step`** (`1..1000000`, `max >= min`), **`edit_current_value`** (`>= minimum_individual_next` — уменьшение возвращает **`409 counter_value_would_repeat_id`**!). Примечание: `novus-installer` резервирует `NID-0000000`. |
| **`integrations`** (`SettingsIntegrationsTab.vue`) | Cloudflare DNS, SMTP, Telegram, Steam, OAuth-провайдеры, опциональный ИИ (`ai.nova_endpoint` / `ai.nova_api_key`), проверка состояния (`/api/integrations/health`), синхронизация реестра модулей (`/api/integrations/modules/registry/{status,sync}`), подтверждение мастер-ключа |
| **`notifications`** (`SettingsNotificationsTab.vue`) | Каналы исходящей доставки и тестовые уведомления (Email, Telegram `/api/ims/telegram/test`, вебхуки) |
| **`nodes`** (`SettingsNodesTab.vue`) | **`games_pct`** (`0..100`, шаг `5`), `cpu_max` / `ram_max` / `disk_max` (`min=0`) |
| **`users`** (`SettingsUsersTab.vue`) | Переопределения по умолчанию (например, переопределение GSLT `maxlength=191`) |
| **`security`** (`SettingsSecurityTab.vue`) | Security Entrance **`port`** (`1..65535`), **`window_seconds`** (`30..86400`), **`max_attempts`** (`1..1000`), **`block_seconds`** (`60..604800`), состояние/инициализация/ключ восстановления мастер-ключа, развёртывание Cloudflare KMS, предпросмотр и запуск миграций БД |
| **`sso`** (`SettingsSsoTab.vue` → `SsoSettingsView.vue`) | Разделение на **собственный IdP (`novus-id`)** и **внешний OIDC (`sso_external`, с горячей перезагрузкой)**. Подвкладки: **`clients`**, **`providers`**, **`mail`**. Модальные окна: **`ClientEditorModal.vue`** (`general`/`routing`, загрузка логотипа `png`/`jpeg`/`webp`/`svg+xml`/`x-icon`), **`ProvidersConfigModal.vue`**, **`MailGatewayTab.vue`**. Включает **однокликовую подготовку TLS/Nginx для NOVUS•ID** (`2674232`), проверку внешнего issuer (`/api/novusid/admin/external/probe`), отзыв аудит-сессий и переключатель **`enforce_panel_login`** (`a8d7e8e` — всегда держите под рукой аварийный URL `?local=1`!). |

---

## 4. Безопасность (`/security`, `SecurityIndex.vue`)

Требует разрешений `security.hub.{view,rotate}`, `security.firewall.manage` или `security.ssh.manage`.

| Вкладка | Элементы управления и модальные окна | Поддерживающие API |
| --- | --- | --- |
| **`firewall`** | Включение/отключение UFW, список правил, добавление/удаление правила (`security-rule-modal`: `target`, `comment`; подтверждение деструктивных действий через `security-confirm-modal`) | `/api/security/firewall/{status,add,remove,enable,disable}` |
| **`fail2ban`** | Список jail, просмотр заблокированных IP, разблокировка адреса | `/api/security/fail2ban/{jails,status,unban}` |
| **`ssh`** | Просмотр конфигурации SSH узла только в режиме чтения | `/api/security/ssh/config` |

---

## 5. Отдельный экран терминала (`/terminal`, `TerminalIndex.vue`)

> **Важное замечание о поведении (`0.12.1-dev`):** Отдельный экран `/terminal` в настоящее время предоставляет **боковую панель просмотра журналов** (`GET /api/terminal/files`), а **не** живую интерактивную оболочку. Его внутренняя функция `buildSocketUrl()` возвращает `null` и при подключении устанавливает `lastError = 'pty_instance_required'`.
>
> **Как открыть живую интерактивную PTY-оболочку:** Откройте **Инфраструктура → Dockers → Серверы → `<экземпляр>` → вкладка Console** (`/dockers/servers/:id`), работающую на базе `InstanceConsole.vue` (`POST /api/instances/{nid}/pty-ticket` → `GET /ws/instances/{nid}/pty?ticket=...`).
>
> Также обратите внимание: модуль `terminal` сопоставлен в `allowedPanelModules` (`platform.terminal.access`, `instance.console`), а SSH-порт `:2022` у `novus-agent` работает **только для SFTP**.
