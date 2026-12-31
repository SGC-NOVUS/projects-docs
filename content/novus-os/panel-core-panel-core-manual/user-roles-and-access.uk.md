---
id: user-roles-and-access
cluster: novus-os
category: panel-core-panel-core-manual
order: 30
status: active
version: 0.12.1-dev
title: "Ролі, дозволи та контроль доступу"
description: "Точний каталог усіх 7 попередньо визначених системних ролей, граф успадкування, усі 53 попередньо визначені дозволи PostgreSQL (0014, 0029, 0042), примітка щодо прямого надання прав db_manager, зіставлення allowedPanelModules, групи політик OIM, правила VFS та step-up MFA з кодом HTTP 423."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/user/roles-and-access.md
managed_by: sync_private_docs
---
# Ролі, дозволи та контроль доступу

NOVUS-OS забезпечує авторизацію виключно на бекенді Go (`identityRouteBoundary`, `iam`, групи політик OIM та `vfs_access_rules`). Приховування кнопок у Vue є суто зручністю інтерфейсу — кожен запит API авторизується незалежно.

> **Застарілі ролі хостингу відсутні:** NOVUS-OS ініціалізує рівно **7 системних ролей** (`0003_novus_id_runtime_pg18.sql` та `0014_novus_id_iam_vfs_baseline_pg18.sql`). У системі **немає** вбудованих ролей `reseller`, `manager`, `support` або `client`. Кінцеві користувачі без прав доступу до панелі використовують `https://id.domain.com/account` або дозволи субкористувача на рівні окремого екземпляра.

---

## 1. Попередньо визначені системні ролі та граф успадкування

Усі 7 ролей створюються з параметрами `is_system = TRUE` та `is_template = FALSE` (захищені від видалення й редагування в інтерфейсі IAM):

```mermaid
flowchart BT
  V["viewer (global)"] --> O["operator (global)"]
  O --> A["admin (global)"]
  A --> GA["global_admin (global)"]
  GA --> SA["system_admin (global · Passkey mandatory)"]
  O --> SrvA["server_admin (scoped: server)"]
  V --> DBM["db_manager (scoped: database)"]
```

| Роль | Область дії | Пряме та транзитивне успадкування (`0014`) | Підсумок прямих призначень |
| --- | --- | --- | --- |
| **`viewer`** | `global` | — | Базовий доступ лише для читання (`access.dashboard.view`, `platform.dashboard.view`, `platform.instances.read`, `platform.agents.read`, `platform.vfs.read`, `platform.monitoring.read`, `platform.matrix.read`, `platform.bots.read`, `platform.backup.read`, `access.identity.read`) |
| **`operator`** | `global` | `viewer` (1) | Щоденні операції середовища виконання (`infra.container.*`, `platform.instances.write`, `platform.vfs.write`, `platform.site.manage`, `platform.backup.create`, `platform.incident.manage`, `platform.database.manage`, `instance.*` крім `instance.admin`, відкладені `matrix.sync`/`loader.*`/`bots.manage`) |
| **`server_admin`** | `server` | `operator` (1), `viewer` (2) | Керування середовищем виконання та екземплярами в межах сервера (`platform.instances.{read,write}`, `platform.vfs.{read,write}`, `platform.site.manage`, `platform.backup.read`, `platform.bots.{read,manage}`, `instance.*` крім `instance.admin`) |
| **`db_manager`** | `database` | `viewer` (1) | **Не отримує жодного прямого призначення в `role_permissions` у міграціях `0014` або `0042`!** Адміністратор має явно надати `platform.database.manage`, `platform.database.backup.export` та/або `platform.database.backup.restore` перед призначенням цієї ролі для завдань DBA. |
| **`admin`** | `global` | `operator` (1), `viewer` (2) | Широкі адміністративні права, включно з `platform.instances.admin`, `platform.vfs.root` *(критичний)*, `platform.settings.manage`, `platform.api_token.reveal` *(критичний)*, `platform.backup.restore`, `access.user.manage`, `access.identity.{read,manage}`, `iam.role.manage`, `security.*`, `platform.database.backup.{export,restore}` *(критичний)* |
| **`global_admin`** | `global` | `admin` (1), `operator` (2), `viewer` (3) | Призначається обліковому запису **`NID-0000000`** інсталятором `novus-installer` `v0.2.4-dev+`, щоб вхід за паролем під час первинного розгортання працював без заздалегідь зареєстрованого Passkey |
| **`system_admin`** | `global` | `global_admin` (1), `admin` (2), `operator` (3), `viewer` (4) | Найвища роль власника — **суворо вимагає заздалегідь зареєстрованого ключа WebAuthn Passkey** (інакше повертається `identity_mfa_unavailable`) |

---

## 2. Повний каталог усіх 53 попередньо визначених дозволів

Точні дані з міграцій `0014_novus_id_iam_vfs_baseline_pg18.sql` (**50**), `0029_novus_id_registry_permissions_pg18.sql` (**2**) та `0042_novus_id_database_restore_permission_pg18.sql` (**1**). Скорочення ролей: `v`=`viewer`, `o`=`operator`, `sv`=`server_admin`, `a`=`admin`, `ga`=`global_admin`, `sa`=`system_admin`. *(Примітка: роль `db_manager` не має жодного прямого запису в таблиці нижче.)*

| Ключ дозволу | Критичний | Прямі записи `role_permissions` (`effect='allow'`) | Міграція / примітки |
| --- | :---: | --- | --- |
| `access.dashboard.view` | — | `v, o, sv, a, ga, sa` | `0014` · Step-up перевіряється у `stepUpModules` |
| `platform.dashboard.view` | — | `v, o, a, ga, sa` | `0014` (`sv` успадковує через `o`) |
| `access.identity.read` | — | `v, o, a, ga` | `0014` (`sa` успадковує) |
| `access.identity.manage` | — | `a, ga` | `0014` (`sa` успадковує) |
| `access.user.manage` | — | `a` | `0014` (`ga, sa` успадковують) |
| `iam.role.manage` | — | `a, ga` | `0014` (`sa` успадковує) |
| `infra.container.start` | — | `o, a` | `0014` |
| `infra.container.stop` | — | `o, a` | `0014` |
| `infra.container.restart` | — | `o, a` | `0014` |
| `platform.agents.read` | — | `v, o, sv, a, ga, sa` | `0014` |
| `platform.instances.read` | — | `v, o, sv, a, ga, sa` | `0014` |
| `platform.instances.write` | — | `o, sv, a, ga, sa` | `0014` |
| `platform.instances.admin` | — | `a, ga, sa` | `0014` · Перевіряється воркерами розкладів і перенесень |
| `instance.read` | — | `o, sv, a, ga, sa` | `0014` |
| `instance.console` | — | `o, sv, a, ga, sa` | `0014` · Доступ до термінала PTY |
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
| `platform.vfs.root` | **ТАК** | `a, ga, sa` | `0014` · Область кореневої файлової системи |
| `platform.site.manage` | — | `o, sv, a, ga, sa` | `0014` |
| `platform.monitoring.read` | — | `v, o, sv, a, ga, sa` | `0014` |
| `platform.incident.manage` | — | `o, a` | `0014` · IMS / сторінки статусу |
| `platform.backup.read` | — | `v, o, sv, a, ga, sa` | `0014` |
| `platform.backup.create` | — | `o, a` | `0014` |
| `platform.backup.restore` | — | `a` | `0014` (`ga, sa` успадковують) |
| `platform.database.manage` | — | `o, a, ga` | `0014` · Step-up перевіряється у `stepUpModules` |
| `platform.database.backup.export` | — | `a, ga` | `0014` |
| `platform.database.backup.restore` | **ТАК** | `a, ga` | `0042` · Відновлення артефакту MariaDB у нову схему |
| `platform.settings.manage` | — | `a, ga, sa` | `0014` · Також керує доступом до `scheduler` у маніфесті UI |
| `platform.api_token.reveal` | **ТАК** | `a, ga, sa` | `0014` |
| `security.hub.view` | — | `a, ga, sa` | `0014` |
| `security.hub.rotate` | — | `a, ga, sa` | `0014` |
| `security.firewall.manage` | — | `a, ga, sa` | `0014` |
| `security.ssh.manage` | — | `a, ga, sa` | `0014` |
| `platform.registry.read` | — | *(не ініціалізовано)* | `0029` · Потрібне явне надання |
| `platform.registry.admin` | **ТАК** | *(не ініціалізовано)* | `0029` · Потрібне явне надання |
| `platform.matrix.read` | — | `v, o, a, ga, sa` | `0014` · UI/API відкладено до v1.1 |
| `platform.matrix.sync` | — | `o, a, ga, sa` | `0014` · UI/API відкладено до v1.1 |
| `platform.loader.manage` | — | `o, a, ga, sa` | `0014` · UI/API відкладено до v1.1 |
| `platform.loader.publish` | — | `o, a, ga, sa` | `0014` · UI/API відкладено до v1.1 |
| `platform.bots.read` | — | `v, o, sv, a, ga, sa` | `0014` · UI/API відкладено до v1.1 |
| `platform.bots.manage` | — | `o, sv, a, ga, sa` | `0014` · UI/API відкладено до v1.1 |

> **Важлива відмінність у маніфестах:** файли `SGC-NOVUS/modules/*/module.json` досі містять застарілі рядкові назви (`platform.backups.read`, `platform.databases.manage`, `platform.users.manage`, `auth:login`, `ai:chat:invoke`). Авторитетними ключами перевірки в PostgreSQL 18 та `novus-panel` є **53 ключі, наведені вище**.

---

## 3. Зіставлення видимості модулів бічної панелі (`allowedPanelModules`)

Файл `core-go/internal/domains/security/delivery/http/handlers.go` обчислює поле `allowed_modules`, яке повертає `/api/auth/permissions-manifest`:

| ID модуля | Необхідні дозволи (будь-який збіг) |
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
| `profile` | Завжди дозволено (`panelRegistry.profile.module: null`) |

> Примітка: модуль `terminal` включено як до `allowedPanelModules`, так і до `allowedIdentityModules` для дозволів `platform.terminal.access` та `instance.console`. Інтерактивний PTY-доступ до екземпляра працює в `/dockers/servers/:id` → **Console** (`InstanceConsole.vue`).

---

## 4. Динамічні групи політик OIM, правила VFS та заявки на доступ

### Динамічні групи політик (`/api/iam/policy-group*`)
Налаштовуються в розділі **Система → Користувачі → IAM**:
- Підтримують **пріоритет** (`0..9999`), перемикачі ввімкнення/вимкнення, прив'язки ролей та політик.
- Використовуються для застосування **умовних списків дозволених IP** (діапазони CIDR для VPN / офісу) та **step-up MFA** на ендпоінтах підвищеного ризику.
- Системні групи політик захищені (`iam_policy_group_system_protected`).

### Правила доступу до шляхів VFS (`vfs_access_rules`, `/api/iam/vfs-rules*`)
Деталізовані обмеження файлової системи з ключем `(subject_type, subject_id, agent_id, path_prefix)`:
- `subject_type`: `user` або `role`
- `agent_id`: конкретний UUIDv7 вузла або `*`
- `mode`: `ro` (лише читання) або `rw` (читання й запис)
- Застосовуються поверх режиму ізоляції `novus-agent` (типово `scoped_runtime`).

### Субкористувачі екземплярів і заявки на доступ
- Власники та адміністратори екземплярів надають доступ субкористувачам для окремого екземпляра у `/dockers/servers/:id` → вкладка **Access** (`/api/instances/subusers/{grant,revoke}`).
- Звичайні користувачі надсилають запит на розширений доступ через `/profile` → **Request Access** (`POST /api/users/orders/create`), а адміністратори розглядають заявки в `/users` → **Черга розгляду заявок на доступ** (`all` / `pending` / `provisioned` / `denied`).

---

## 5. Коди стану HTTP та Step-Up MFA (`423 step_up_required`)

| Код HTTP | Значення | Дія користувача |
| --- | --- | --- |
| **`401 Unauthorized`** | Відсутній, прострочений або недійсний cookie сесії чи API-ключ | Увійдіть повторно на `/login` або перевірте токен `Authorization: Bearer` |
| **`403 Forbidden`** | Автентифікованому обліковому запису бракує потрібного дозволу чи області дії | Надішліть запит доступу через `/profile` або перевірте призначену роль і політику OIM |
| **`423 Locked` (`step_up_required`)** | Захищена дія вимагає свіжого підтвердження TOTP | Введіть поточний 6-значний код TOTP у модальному вікні та повторіть спробу |
