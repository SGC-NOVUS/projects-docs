---
id: user-roles-and-access
cluster: novus-os
category: panel-core-panel-core-manual
order: 30
status: active
version: 0.12.1-dev
title: "Роли, разрешения и контроль доступа"
description: "Точный каталог всех 7 предустановленных системных ролей, граф наследования, все 53 предустановленных разрешения PostgreSQL (0014, 0029, 0042), примечание о прямой выдаче прав db_manager, сопоставление allowedPanelModules, группы политик OIM, правила VFS и step-up MFA с кодом HTTP 423."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/user/roles-and-access.md
managed_by: sync_private_docs
---
# Роли, разрешения и контроль доступа

NOVUS-OS обеспечивает авторизацию строго на бэкенде Go (`identityRouteBoundary`, `iam`, группы политик OIM и `vfs_access_rules`). Скрытие кнопок во Vue служит исключительно для удобства интерфейса — каждый запрос API проходит независимую авторизацию.

> **Устаревшие роли хостинга отсутствуют:** NOVUS-OS инициализирует ровно **7 системных ролей** (`0003_novus_id_runtime_pg18.sql` и `0014_novus_id_iam_vfs_baseline_pg18.sql`). В системе **нет** встроенных ролей `reseller`, `manager`, `support` или `client`. Конечные пользователи без прав доступа к панели используют `https://id.domain.com/account` или разрешения субпользователя на уровне отдельного экземпляра.

---

## 1. Предустановленные системные роли и граф наследования

Все 7 ролей создаются с параметрами `is_system = TRUE` и `is_template = FALSE` (защищены от удаления и редактирования в интерфейсе IAM):

```mermaid
flowchart BT
  V["viewer (global)"] --> O["operator (global)"]
  O --> A["admin (global)"]
  A --> GA["global_admin (global)"]
  GA --> SA["system_admin (global · Passkey mandatory)"]
  O --> SrvA["server_admin (scoped: server)"]
  V --> DBM["db_manager (scoped: database)"]
```

| Роль | Область действия | Прямое и транзитивное наследование (`0014`) | Сводка прямых назначений |
| --- | --- | --- | --- |
| **`viewer`** | `global` | — | Базовый доступ только для чтения (`access.dashboard.view`, `platform.dashboard.view`, `platform.instances.read`, `platform.agents.read`, `platform.vfs.read`, `platform.monitoring.read`, `platform.matrix.read`, `platform.bots.read`, `platform.backup.read`, `access.identity.read`) |
| **`operator`** | `global` | `viewer` (1) | Повседневные операции среды выполнения (`infra.container.*`, `platform.instances.write`, `platform.vfs.write`, `platform.site.manage`, `platform.backup.create`, `platform.incident.manage`, `platform.database.manage`, `instance.*` кроме `instance.admin`, отложенные `matrix.sync`/`loader.*`/`bots.manage`) |
| **`server_admin`** | `server` | `operator` (1), `viewer` (2) | Управление средой выполнения и экземплярами в пределах сервера (`platform.instances.{read,write}`, `platform.vfs.{read,write}`, `platform.site.manage`, `platform.backup.read`, `platform.bots.{read,manage}`, `instance.*` кроме `instance.admin`) |
| **`db_manager`** | `database` | `viewer` (1) | **Не получает ни одного прямого назначения в `role_permissions` в миграциях `0014` или `0042`!** Администратор должен явно назначить `platform.database.manage`, `platform.database.backup.export` и/или `platform.database.backup.restore` перед использованием этой роли для задач DBA. |
| **`admin`** | `global` | `operator` (1), `viewer` (2) | Широкие административные права, включая `platform.instances.admin`, `platform.vfs.root` *(критическое)*, `platform.settings.manage`, `platform.api_token.reveal` *(критическое)*, `platform.backup.restore`, `access.user.manage`, `access.identity.{read,manage}`, `iam.role.manage`, `security.*`, `platform.database.backup.{export,restore}` *(критическое)* |
| **`global_admin`** | `global` | `admin` (1), `operator` (2), `viewer` (3) | Назначается учётной записи **`NID-0000000`** установщиком `novus-installer` `v0.2.4-dev+`, чтобы вход по паролю при первичной настройке работал без заранее зарегистрированного Passkey |
| **`system_admin`** | `global` | `global_admin` (1), `admin` (2), `operator` (3), `viewer` (4) | Высшая роль владельца — **строго требует заранее зарегистрированный ключ WebAuthn Passkey** (иначе возвращается `identity_mfa_unavailable`) |

---

## 2. Полный каталог всех 53 предустановленных разрешений

Точные данные из миграций `0014_novus_id_iam_vfs_baseline_pg18.sql` (**50**), `0029_novus_id_registry_permissions_pg18.sql` (**2**) и `0042_novus_id_database_restore_permission_pg18.sql` (**1**). Сокращения ролей: `v`=`viewer`, `o`=`operator`, `sv`=`server_admin`, `a`=`admin`, `ga`=`global_admin`, `sa`=`system_admin`. *(Примечание: роль `db_manager` не имеет прямых записей в таблице ниже.)*

| Ключ разрешения | Критическое | Прямые записи `role_permissions` (`effect='allow'`) | Миграция / примечания |
| --- | :---: | --- | --- |
| `access.dashboard.view` | — | `v, o, sv, a, ga, sa` | `0014` · Step-up проверяется в `stepUpModules` |
| `platform.dashboard.view` | — | `v, o, a, ga, sa` | `0014` (`sv` наследует через `o`) |
| `access.identity.read` | — | `v, o, a, ga` | `0014` (`sa` наследует) |
| `access.identity.manage` | — | `a, ga` | `0014` (`sa` наследует) |
| `access.user.manage` | — | `a` | `0014` (`ga, sa` наследуют) |
| `iam.role.manage` | — | `a, ga` | `0014` (`sa` наследует) |
| `infra.container.start` | — | `o, a` | `0014` |
| `infra.container.stop` | — | `o, a` | `0014` |
| `infra.container.restart` | — | `o, a` | `0014` |
| `platform.agents.read` | — | `v, o, sv, a, ga, sa` | `0014` |
| `platform.instances.read` | — | `v, o, sv, a, ga, sa` | `0014` |
| `platform.instances.write` | — | `o, sv, a, ga, sa` | `0014` |
| `platform.instances.admin` | — | `a, ga, sa` | `0014` · Проверяется воркерами расписаний и переносов |
| `instance.read` | — | `o, sv, a, ga, sa` | `0014` |
| `instance.console` | — | `o, sv, a, ga, sa` | `0014` · Доступ к терминалу PTY |
| `instance.files.read` | — | `o, sv, a, ga, sa` | `0014` |
| `instance.files.write` | — | `o, sv, a, ga, sa` | `0014` |
| `instance.power.start` | — | `o, sv, a, ga, sa` | `0014` |
| `instance.power.stop` | — | `o, sv, a, ga, sa` | `0014` |
| `instance.power.restart` | — | `o, sv, a, ga, sa` | `0014` |
| `instance.power.kill` | — | `o, sv, a, ga, sa` | `0014` |
| `instance.backups.read` | — | `o, sv, a, ga, sa` | `0014` |
| `instance.backups.create` | — | `o, sv, a, ga, sa` | `0014` |
| `instance.backups.restore` | — | `o, sv, a, ga, sa` | `0014` |
| `instance.settings.read` | — | `o, sv, a, ga, sa` | `0014` |
| `instance.settings.write` | — | `o, sv, a, ga, sa` | `0014` |
| `instance.admin` | — | `a, ga, sa` | `0014` |
| `platform.vfs.read` | — | `v, o, sv, a, ga, sa` | `0014` |
| `platform.vfs.write` | — | `o, sv, a, ga, sa` | `0014` |
| `platform.vfs.root` | **ДА** | `a, ga, sa` | `0014` · Область корневой файловой системы |
| `platform.site.manage` | — | `o, sv, a, ga, sa` | `0014` |
| `platform.monitoring.read` | — | `v, o, sv, a, ga, sa` | `0014` |
| `platform.incident.manage` | — | `o, a` | `0014` · IMS / страницы статуса |
| `platform.backup.read` | — | `v, o, sv, a, ga, sa` | `0014` |
| `platform.backup.create` | — | `o, a` | `0014` |
| `platform.backup.restore` | — | `a` | `0014` (`ga, sa` наследуют) |
| `platform.database.manage` | — | `o, a, ga` | `0014` · Step-up проверяется в `stepUpModules` |
| `platform.database.backup.export` | — | `a, ga` | `0014` |
| `platform.database.backup.restore` | **ДА** | `a, ga` | `0042` · Восстановление артефакта MariaDB в новую схему |
| `platform.settings.manage` | — | `a, ga, sa` | `0014` · Также управляет доступом к `scheduler` в манифесте UI |
| `platform.api_token.reveal` | **ДА** | `a, ga, sa` | `0014` |
| `security.hub.view` | — | `a, ga, sa` | `0014` |
| `security.hub.rotate` | — | `a, ga, sa` | `0014` |
| `security.firewall.manage` | — | `a, ga, sa` | `0014` |
| `security.ssh.manage` | — | `a, ga, sa` | `0014` |
| `platform.registry.read` | — | *(не предустановлено)* | `0029` · Требуется явная выдача |
| `platform.registry.admin` | **ДА** | *(не предустановлено)* | `0029` · Требуется явная выдача |
| `platform.matrix.read` | — | `v, o, a, ga, sa` | `0014` · UI/API отложены до v1.1 |
| `platform.matrix.sync` | — | `o, a, ga, sa` | `0014` · UI/API отложены до v1.1 |
| `platform.loader.manage` | — | `o, a, ga, sa` | `0014` · UI/API отложены до v1.1 |
| `platform.loader.publish` | — | `o, a, ga, sa` | `0014` · UI/API отложены до v1.1 |
| `platform.bots.read` | — | `v, o, sv, a, ga, sa` | `0014` · UI/API отложены до v1.1 |
| `platform.bots.manage` | — | `o, sv, a, ga, sa` | `0014` · UI/API отложены до v1.1 |

> **Важное различие в манифестах:** файлы `SGC-NOVUS/modules/*/module.json` по-прежнему содержат устаревшие строковые имена (`platform.backups.read`, `platform.databases.manage`, `platform.users.manage`, `auth:login`, `ai:chat:invoke`). Авторитетными ключами проверки в PostgreSQL 18 и `novus-panel` являются **53 ключа выше**.

---

## 3. Сопоставление видимости модулей боковой панели (`allowedPanelModules`)

Файл `core-go/internal/domains/security/delivery/http/handlers.go` вычисляет поле `allowed_modules`, возвращаемое эндпоинтом `/api/auth/permissions-manifest`:

| ID модуля | Требуемые разрешения (любое совпадение) |
| --- | --- |
| `dashboard` | `access.dashboard.view`, `view.dashboard` |
| `ims` | `platform.incident.manage` |
| `websites` | `platform.site.manage` |
| `dockers` | `platform.instances.{read,write,admin}`, `instance.read`, `instance.console` |
| `agents` | `platform.agents.read` |
| `files` | `platform.vfs.{read,write}` |
| `monitoring` | `platform.monitoring.read`, `platform.incident.manage` |
| `databases` | `platform.database.manage`, `platform.database.backup.export` |
| `security` | `security.hub.{view,rotate}`, `security.firewall.manage`, `security.ssh.manage` |
| `settings` | `platform.settings.manage` |
| `scheduler` | `platform.settings.manage` |
| `terminal` | `platform.terminal.access`, `instance.console` |
| `users` | `access.identity.{read,manage}` |
| `backups` | `platform.backup.{read,create,restore}` |
| `profile` | Всегда разрешён (`panelRegistry.profile.module: null`) |

> Примечание: модуль `terminal` включён как в `allowedPanelModules`, так и в `allowedIdentityModules` для разрешений `platform.terminal.access` и `instance.console`. Интерактивный PTY-доступ к экземпляру работает по пути `/dockers/servers/:id` → **Console** (`InstanceConsole.vue`).

---

## 4. Динамические группы политик OIM, правила VFS и заявки на доступ

### Динамические группы политик (`/api/iam/policy-group*`)
Настраиваются в разделе **Система → Пользователи → IAM**:
- Поддерживают **приоритет** (`0..9999`), переключатели включения/отключения, привязки ролей и политик.
- Используются для применения **условных списков разрешённых IP** (диапазоны CIDR для VPN / офиса) и **step-up MFA** на эндпоинтах повышенного риска.
- Системные группы политик защищены (`iam_policy_group_system_protected`).

### Правила доступа к путям VFS (`vfs_access_rules`, `/api/iam/vfs-rules*`)
Детализированные ограничения файловой системы с ключом `(subject_type, subject_id, agent_id, path_prefix)`:
- `subject_type`: `user` или `role`
- `agent_id`: конкретный UUIDv7 узла или `*`
- `mode`: `ro` (только чтение) или `rw` (чтение и запись)
- Применяются поверх режима изоляции `novus-agent` (по умолчанию `scoped_runtime`).

### Субпользователи экземпляров и заявки на доступ
- Владельцы и администраторы экземпляров выдают доступ субпользователям для конкретного экземпляра в разделе `/dockers/servers/:id` → вкладка **Access** (`/api/instances/subusers/{grant,revoke}`).
- Обычные пользователи запрашивают расширенный доступ через `/profile` → **Request Access** (`POST /api/users/orders/create`), а администраторы рассматривают заявки в `/users` → **Очередь рассмотрения заявок на доступ** (`all` / `pending` / `provisioned` / `denied`).

---

## 5. Коды состояния HTTP и Step-Up MFA (`423 step_up_required`)

| Код HTTP | Значение | Действие пользователя |
| --- | --- | --- |
| **`401 Unauthorized`** | Отсутствующий, истёкший или недействительный cookie сессии либо API-ключ | Войдите повторно через `/login` или проверьте токен `Authorization: Bearer` |
| **`403 Forbidden`** | Аутентифицированной учётной записи не хватает требуемого разрешения или области действия | Запросите доступ через `/profile` либо проверьте назначенную роль и политику OIM |
| **`423 Locked` (`step_up_required`)** | Защищённое действие требует свежего подтверждения TOTP | Введите текущий 6-значный код TOTP в модальном окне и повторите попытку |
