---
id: user-administration
cluster: novus-os
category: panel-core-panel-core-manual
order: 70
status: active
version: 0.12.1-dev
title: "Посібник із системи та адміністрування"
description: "Повний посібник адміністратора щодо розділів «Користувачі та IAM» (/users), «Планувальник і Script Hub» (/scheduler), 9 вкладок «Налаштувань», включно з номенклатурою та SSO/зовнішнім OIDC (/settings), Security Hub UFW/Fail2Ban/SSH (/security), а також поведінки окремого екрана /terminal."
last_updated: '2026-12-31'
source_locale: en
locale: uk
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/user/administration.md
managed_by: sync_private_docs
translation_status: translated
---
# Посібник із системи та адміністрування

Охоплює групи бічного меню **«Система»** та **«Адміністрування»**: **Користувачі та IAM (`/users`)**, **Планувальник (`/scheduler`)**, **Налаштування (`/settings`)**, **Безпека (`/security`)** та **Термінал (`/terminal`)**.

---

## 1. Користувачі та IAM (`/users`, `UsersPanelFeatureModule.vue`)

Потребує дозволів `access.identity.read` / `access.identity.manage` / `access.user.manage` (та `iam.role.manage` для ролей і груп політик).

### Розділи
1. **Каталог користувачів:** створення (`users-create-modal`, поле `email` перевіряється як `type="email"`), запрошення, оновлення, видалення, призначення ролі (`users-role-modal`), перемикання стану активний/призупинений, скидання MFA/TOTP, перегляд і відкликання сесій (`revoke`, `revoke-all`), імперсонація (із записом в аудит) і перегляд бічної панелі деталей (`users-detail-drawer`).
2. **Черга розгляду заявок на доступ:** фільтрація за `all` / `pending` / `provisioned` / `denied`; схвалення або відхилення запитів, надісланих із `/profile` (`users-review-decision`).
3. **Матриця ролей і дозволів IAM (`users-role-editor`):** створення/редагування користувацьких ролей та перемикання дозволів. **Усі 7 попередньо визначених системних ролей доступні лише для читання** (`iam_system_role_protected`). Памʼятайте, що роль `db_manager` створюється без прямих прав на бази даних у міграціях `0014`/`0042` — за потреби призначайте їх явно.
4. **Динамічні групи політик OIM (`users-policy-group-editor`):** пріоритет **`0..9999`**, перемикання привʼязок ролей і політик, умовні білі списки IP-адрес та правила покрокового підтвердження MFA (step-up).
5. **Правила доступу VFS:** обмеження шляхів файлової системи за `subject_type` (`user`\|`role`), `subject_id`, `agent_id` (UUID або `*`), `path_prefix`, `mode` (`ro`\|`rw`) і `label` (`/api/iam/vfs-rules*`).

### Підтримувальні ендпоінти
- `/api/users` (+ `/create`, `/update`, `/delete`, `/invite`, `/role`, `/set-role`, `/toggle`, `/reset-mfa`, `/sessions`, `/session/revoke`, `/sessions/revoke`, `/sessions/revoke-all`, `/impersonate`, `/orders/create`, `/orders/{mode}`)
- `/api/iam/{overview,roles,permissions,role/*,policy-groups,policy-group/*,vfs-rules,vfs-rules/create,vfs-rules/delete}`

---

## 2. Планувальник і Script Hub (`/scheduler`, `SchedulerIndex.vue`)

Безперервно обчислюється компонентом **`automatic_scheduler`** (`novus-panel`) і надсилається через `panel_command_worker` у `novus-agent` (`scheduler.task.execute`). Перевіряється за ліцензією через `VerifyLicense`, коли задано `NOVUS_LICENSE_ENFORCEMENT=on`.

### Вкладки та модальні вікна
- **Вкладки:** `system` · `user`.
- **`scheduler-task-modal`:** `task_type`, `name`, `node_agent_id`, `action`, `target`, `args_text`, `script_ref`, `script_source`, `url`, `method`, `headers_json`, `body`, `preflight_json`, `cloud_sync`, `is_active`, **`timeout_sec`** (`1..120`).
  - **Поля та діапазони розкладу:** `mode`, `time` (`type="time"`), `anchor_date` (`type="date"`), `at` (`type="datetime-local"`), **`minute`** (`0..59`), **`day`** (`1..31`), `weekday`, **`interval`** (`1..365` днів / `1..1440` хв / `1..3600` с залежно від режиму).
- **`scheduler-script-hub` і `scheduler-script-preview`:** створення, читання, редагування, попередній перегляд і видалення багаторазових скриптів (`slug`, `name`, `description`, `content`).

### Підтримувальні ендпоінти
`/api/scheduler/{list,types,add,update,remove,run,run-due,history,preview,script-hub,script/read,script/save,script/delete}`.

> **Поширена помилка:** `scheduler_agent_contract_missing` — переконайтеся, що на цільовому `novus-agent` налаштовані `NOVUS_AGENT_PANEL_URL` і спільний секрет/токен.

---

## 3. Налаштування (`/settings`, `SettingsPanelFeatureModule.vue`)

### Активні вкладки та ключові модальні вікна
Основні вкладки в розділі «Налаштування»: **`core`**, **`appearance`**, **`nomenclature`**, **`integrations`**, **`notifications`**, **`security`**, **`sso`** *(плюс вбудовані вкладки `users` і `nodes` за відповідної маршрутизації; файл `SettingsResourcePoolsTab.vue` існує на диску, але виключений із `primaryTabs` разом із `users`/`nodes`)*.

Глобальні оверлеї:
- **`settings-kv-editor`** — редактор необроблених пар категорія/ключ/значення (прапорець, число `1..65535`, URL, пароль, опис)
- **Редактор Integration Hub** — динамічна форма провайдера (`smtp_port` `1..65535`, зашифровані поля паролів, канонічний OAuth redirect URI лише для читання для `discord`, `google`, `github`, `steam`, `telegram`, `microsoft`)
- **`settings-delete-modal`** — вимагає ввести **точну назву ключа**, перш ніж розблокується кнопка «Видалити»
- **Зашифрований експорт / імпорт JSON** — файл `.json` + підтвердження парольної фрази + перевірка Step-Up TOTP

### Точна конфігурація та межі валідації за вкладками

| Вкладка | Ключові параметри та точні діапазони клієнтської валідації |
| --- | --- |
| **`core`** (`SettingsCoreTab.vue`) | **`panel_port`** (`1..65535`), **`session_timeout`** (`5..10080` хв), **`agent_request_timeout`** (`3..120` с), **`agent_connection_timeout`** (`1..60` с), **`prune_logs_age`** (`1..365` днів), резервний URL публічної документації (`https://docs.domain.com`) |
| **`appearance`** (`SettingsAppearanceTab.vue`) | Назва панелі, шаблон заголовка вкладки браузера, завантаження логотипа (обмеження Nginx **`3 MiB`** на `/api/branding/upload`), очищення логотипа, світла/темна тема + 4 варіанти оформлення *(у CSS псевдоніми підтримуються для пар `neon_blue`/`neon-blue` і `midnight`/`nebula`)* |
| **`nomenclature`** (`SettingsNomenclatureTab.vue`) | Дворівневі ідентифікатори: незмінний внутрішній **UUIDv7** + монотонні публічні префікси (`NID-`, `NOD-`, `NGP-`, `SVC-`, `WEB-`, `GRP-`, `SES-`, `TRX-`, `TCK-`, `MSG-`, `AUD-`, `MTX-`, `DOC-`). Спільний та індивідуальний режими лічильників! **`edit_name`** (`required`, `maxlength=191`), **`edit_prefix`** (`maxlength=32`), **`edit_description`** (`maxlength=255`), **`edit_format_pattern`** (`maxlength=191`), **`edit_pad_length`** (`1..20`), **`edit_min_step`/`edit_max_step`** (`1..1000000`, `max >= min`), **`edit_current_value`** (`>= minimum_individual_next` — зменшення повертає **`409 counter_value_would_repeat_id`**!). Примітка: `novus-installer` резервує `NID-0000000`. |
| **`integrations`** (`SettingsIntegrationsTab.vue`) | Cloudflare DNS, SMTP, Telegram, Steam, OAuth-провайдери, опціональний ШІ (`ai.nova_endpoint` / `ai.nova_api_key`), перевірка стану (`/api/integrations/health`), синхронізація реєстру модулів (`/api/integrations/modules/registry/{status,sync}`), підтвердження майстер-ключа |
| **`notifications`** (`SettingsNotificationsTab.vue`) | Канали вихідної доставки та тестові сповіщення (Email, Telegram `/api/ims/telegram/test`, вебхуки) |
| **`nodes`** (`SettingsNodesTab.vue`) | **`games_pct`** (`0..100`, крок `5`), `cpu_max` / `ram_max` / `disk_max` (`min=0`) |
| **`users`** (`SettingsUsersTab.vue`) | Перевизначення за замовчуванням (наприклад, перевизначення GSLT `maxlength=191`) |
| **`security`** (`SettingsSecurityTab.vue`) | Security Entrance **`port`** (`1..65535`), **`window_seconds`** (`30..86400`), **`max_attempts`** (`1..1000`), **`block_seconds`** (`60..604800`), стан/ініціалізація/ключ відновлення майстер-ключа, розгортання Cloudflare KMS, попередній перегляд і запуск міграцій БД |
| **`sso`** (`SettingsSsoTab.vue` → `SsoSettingsView.vue`) | Поділ на **власний IdP (`novus-id`)** і **зовнішній OIDC (`sso_external`, із гарячим перезавантаженням)**. Підвкладки: **`clients`**, **`providers`**, **`mail`**. Модальні вікна: **`ClientEditorModal.vue`** (`general`/`routing`, завантаження логотипа `png`/`jpeg`/`webp`/`svg+xml`/`x-icon`), **`ProvidersConfigModal.vue`**, **`MailGatewayTab.vue`**. Включає **одноклікове налаштування TLS/Nginx для NOVUS•ID** (`2674232`), перевірку зовнішнього issuer (`/api/novusid/admin/external/probe`), відкликання аудит-сесій і перемикач **`enforce_panel_login`** (`a8d7e8e` — завжди тримайте під рукою аварійний URL `?local=1`!). |

---

## 4. Безпека (`/security`, `SecurityIndex.vue`)

Потребує дозволів `security.hub.{view,rotate}`, `security.firewall.manage` або `security.ssh.manage`.

| Вкладка | Елементи керування та модальні вікна | Підтримувальні API |
| --- | --- | --- |
| **`firewall`** | Увімкнення/вимкнення UFW, список правил, додавання/видалення правила (`security-rule-modal`: `target`, `comment`; підтвердження деструктивних дій через `security-confirm-modal`) | `/api/security/firewall/{status,add,remove,enable,disable}` |
| **`fail2ban`** | Список jail, перегляд заблокованих IP, розблокування адреси | `/api/security/fail2ban/{jails,status,unban}` |
| **`ssh`** | Перегляд конфігурації SSH вузла лише в режимі читання | `/api/security/ssh/config` |

---

## 5. Окремий екран термінала (`/terminal`, `TerminalIndex.vue`)

> **Важлива примітка щодо поведінки (`0.12.1-dev`):** Окремий екран `/terminal` наразі надає **бічну панель перегляду журналів** (`GET /api/terminal/files`), а **не** живу інтерактивну оболонку. Його внутрішня функція `buildSocketUrl()` повертає `null` і під час підключення встановлює `lastError = 'pty_instance_required'`.
>
> **Як відкрити живу інтерактивну PTY-оболонку:** Відкрийте **Інфраструктура → Dockers → Сервери → `<екземпляр>` → вкладка Console** (`/dockers/servers/:id`), що працює на базі `InstanceConsole.vue` (`POST /api/instances/{nid}/pty-ticket` → `GET /ws/instances/{nid}/pty?ticket=...`).
>
> Також зверніть увагу: модуль `terminal` зіставлено в `allowedPanelModules` (`platform.terminal.access`, `instance.console`), а SSH-порт `:2022` у `novus-agent` працює **лише для SFTP**.
