---
id: user-guide-index
cluster: novus-os
category: panel-core-panel-core-manual
order: 10
status: active
version: 0.12.1-dev
title: Повний посібник користувача NOVUS-OS
description: Вичерпний рольовий посібник користувача, що охоплює кожен активний маршрут, групу навігації, елемент верхньої панелі, модальне вікно, поле форми, правило валідації, межу прав доступу та застереження в NOVUS-OS.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/user/index.md
managed_by: sync_private_docs
---
# Повний посібник користувача NOVUS-OS

Цей посібник документує **кожен активний екран, вкладку, модальне вікно, поле форми, правило клієнтської валідації, бекенд-ендпоінт, межу ролей та відоме експлуатаційне застереження** в **NOVUS-OS `0.12.1-dev`** (`agent-core` `v0.8.1-dev`, `installer` `v0.2.4-dev`, PostgreSQL `18`, вбудований інтерфейс Vue 3.5 / Tailwind CSS 4.3).

Усі імена хостів (`panel.domain.com`, `id.domain.com`, `node1.domain.com`, `node2.domain.com`, `site.domain.com`, `admin@domain.com`, `security@domain.com`) є нейтральними заповнювачами.

> **Примітка щодо вбудованої Go-збірки:** коли `panel-core` збирає `core-go/web/dist` (`__NOVUS_INCLUDE_V11_MODULES__ = false`), три відкладені модулі v1.1 (**Боти** `/services/bots`, **Loader Studio** `/network/loader-studio` та **Редактор матриць** `/matrices`) виключаються як із `panelRegistry`, так і з бічної панелі `AppShell.vue`.

---

## 1. Анатомія оболонки (`AppShell.vue`)

Після автентифікації на `https://panel.domain.com/login` ви працюєте всередині постійного макета `AppShell.vue`, що складається з **бічної панелі**, **верхньої службової панелі**, **робочої області** та **глобальних модальних вікон AppRoot**.

### Верхня службова панель (`<Teleport to="#panel-topbar">`)

| Елемент керування | Поведінка та стан | Базовий ендпоінт / подія |
| --- | --- | --- |
| **Перемикач згортання бічної панелі** | Згортає/розгортає панель навігації (автоматично згортається за ширини нижче `1024px`) | Локальний стан UI |
| **Селектор вузла** | Відображає список зареєстрованих вузлів та зберігає вибір у `localStorage['sgc.selected_node']`; розсилає подію `sgc:node-changed`, щоб подання оновлювалися негайно | `GET /api/agents` |
| **Індикатор групи / маршруту** | Показує активну групу навігації та заголовок екрана | Vue Router `meta.titleKey` |
| **Чипи області Dockers** | Відображаються лише коли `activeRoute === 'dockers'`; перемикають між **Серверами** (`/dockers/servers`) та **Сервісами** (`/dockers/services`) | Vue Router |
| **Швидкий пошук (`Ctrl/Cmd+K`)** | Доступне з клавіатури модальне вікно для миттєвого переходу до маршрутів і дій | Клієнтський індекс |
| **Перемикач ШІ N.O.V.A.** | Відкриває плаваючий віджет асистента (`nova:toggle`, `modules/Nova/components/NovaWidget.vue`) | `POST /api/v1/ai/nova/chat` *(повертає `503 nova_not_configured`, якщо не налаштовано)* |
| **Кнопка оновлення** | Надсилає сигнал оновлення для перезавантаження активного екрана | Користувацька подія |
| **Випадаючий список сповіщень** | Відображає 20 останніх попереджень, завершень фонових завдань і подій вузлів | `GET /api/dashboard/notifications?limit=20` |
| **Перемикач теми** | Перемикає режими Світла / Темна / Системна (`localStorage['sgc.mode']`) | CSS `data-mode` |
| **Селектор мови** | Миттєве перемикання між **англійською (`en`)**, **російською (`ru`)** та **українською (`uk`)** (5 249 ключів, повний паритет) | Лінивий бандл `vue-i18n` |

### Навігація бічної панелі (5 активних груп і точна карта маршрутів)

| Група | Пункт | Канонічний шлях | Застарілі переадресації | Область маршруту (`meta.requiredScopes`) | Посібник |
| --- | --- | --- | --- | --- | --- |
| **Огляд** | Дашборд | `/` | `/dashboard` | `dashboard:read` | [Огляд, моніторинг та IMS](overview-monitoring-ims.md) |
| **Огляд** | IMS / Service Desk | `/service-desk` | `/ims` | `ims:read` | [Огляд, моніторинг та IMS](overview-monitoring-ims.md) |
| **Огляд** | Моніторинг | `/monitoring` | — | `monitoring:read` | [Огляд, моніторинг та IMS](overview-monitoring-ims.md) |
| **Інфраструктура** | Вузли | `/nodes` | `/agents` | `agents:read` | [Інфраструктура: вузли, Docker і вебсайти](infrastructure-workflows.md) |
| **Інфраструктура** | Dockers — Сервери | `/dockers/servers` | `/dockers`, `/servers` | `dockers:read` | [Інфраструктура: вузли, Docker і вебсайти](infrastructure-workflows.md) |
| **Інфраструктура** | Керування сервером | `/dockers/servers/:id` | — | `dockers:read` | [Інфраструктура: вузли, Docker і вебсайти](infrastructure-workflows.md) |
| **Інфраструктура** | Dockers — Сервіси | `/dockers/services` | `/services` | `dockers:read` | [Інфраструктура: вузли, Docker і вебсайти](infrastructure-workflows.md) |
| **Інфраструктура** | Вебсайти (Мережа) | `/network` | `/websites` | `websites:read` | [Інфраструктура: вузли, Docker і вебсайти](infrastructure-workflows.md) |
| **Ресурси** | Бази даних | `/databases` | — | `databases:read` | [Ресурси: бази даних, файли та резервні копії](resources-workflows.md) |
| **Ресурси** | Файли (VFS і хмара) | `/files` | — | `files:read` | [Ресурси: бази даних, файли та резервні копії](resources-workflows.md) |
| **Ресурси** | Резервні копії | `/backups` | — | `backups:read` | [Ресурси: бази даних, файли та резервні копії](resources-workflows.md) |
| **Система** | Користувачі та IAM | `/users` | — | `users:read` | [Система та адміністрування](administration.md) |
| **Система** | Планувальник | `/scheduler` | — | `scheduler:read` | [Система та адміністрування](administration.md) |
| **Адміністрування** | Налаштування | `/settings` | — | `settings:read` | [Система та адміністрування](administration.md) |
| **Адміністрування** | Безпека | `/security` | — | `security:read` | [Система та адміністрування](administration.md) |
| **Адміністрування** | Термінал *(переглядач логів)* | `/terminal` | — | `terminal:read` | [Система та адміністрування](administration.md) |
| *(Футер / меню користувача)* | Профіль | `/profile` | — | Немає *(завжди доступний)* | [Обліковий запис, NOVUS•ID та автентифікація](account-and-auth.md) |

### Футер бічної панелі та діалог розблокування з підвищенням привілеїв (Step-Up)
- **Індикатор стану:** показує активне з'єднання з `novus-panel`.
- **Зведення ідентифікації:** відображає електронну пошту/ім'я користувача та основну роль поточного сеансу.
- **Посилання на профіль:** відкриває `/profile`.
- **Кнопка виходу:** викликає `POST /api/auth/logout` та очищає cookie `__Host-novus-session`.
- **Кнопки модулів, заблокованих вимогою step-up:** якщо `/api/auth/permissions-manifest` позначає модуль у `stepUpModules` (зокрема `dashboard` для `access.dashboard.view` або `databases` для `platform.database.manage`), натискання відкриває нативний `<dialog>`, який запитує **6-значний код TOTP** (`pattern="[0-9]{6}"`, `maxlength="6"`, `required`), і надсилає `POST /api/auth/mfa/verify` із тілом `{ "type": "totp", "payload": { "code": "123456" } }`.

### Глобальні кореневі модальні вікна (`App.vue`)
Два модальні вікна рівня хоста постійно змонтовані глобально, щоб будь-який екран міг відкривати їх через події браузера:
- **Модальне вікно життєвого циклу ОС** (`OsLifecycleModal.vue`, подія `novus:open-os-lifecycle`) — оновлення, пакети, знімки, політики, обслуговування, Ubuntu Pro, ліцензування.
- **Модальне вікно мережевої квоти вузла** (`NodeNetworkQuotaModal.vue`, подія `novus:open-network-quota`) — день розрахункового циклу WAN, ліміт квоти, перевизначення інтерфейсу.

### Відкладені подання v1.1 (виключені з вбудованої Go-збірки)
| Подання | Маршрут | Статус |
| --- | --- | --- |
| **Боти** | `/services/bots` (`/bots`, `/applications`, `/applications/bots`) | Fail-closed у Go (`audit-go-openapi` блокує `/api/bots/telegram/*`) |
| **Loader Studio** | `/network/loader-studio` (`/loader`, `/apps`) | Fail-closed у Go (`audit-go-openapi` блокує `/api/loader/*`) |
| **Редактор матриць** | `/matrices` | UI/API відкладено (`audit-go-openapi` блокує `/api/matrices*`); підписаний gRPC-інтент `matrix.deploy` залишається активним |

---

## 2. Швидкі стартові маршрути за ролями

| Ваша роль | Почніть тут | Повсякденні розділи |
| --- | --- | --- |
| **Кінцевий користувач / клієнт (`https://id.domain.com/account`)** | [Обліковий запис, NOVUS•ID та автентифікація](account-and-auth.md) | Портал облікового запису, Passkeys, TOTP, сеанси, застосунки OAuth2 самообслуговування (`0082`) |
| **Спостерігач (`viewer`)** | [Ролі та доступ](roles-and-access.md) → [Огляд, моніторинг та IMS](overview-monitoring-ims.md) | Дашборд, моніторинг, перегляд ресурсів лише для читання, профіль |
| **Оператор (`operator`) / `server_admin`** | [Інфраструктура](infrastructure-workflows.md) → [Ресурси](resources-workflows.md) | Вузли, Dockers, вебсайти/SSL, файли/VFS, резервні копії, моніторинг, планувальник |
| **Адміністратор баз даних (`db_manager`)** | [Ролі та доступ](roles-and-access.md) *(примітка про надання прав!)* → [Ресурси](resources-workflows.md) | Бази даних (`/databases`), експорти, mTLS `restore/copy` |
| **Адміністратор (`admin` / `global_admin` / `system_admin`)** | [Адміністрування](administration.md) → [Наскрізні сценарії](end-to-end-journeys.md) | Користувачі/IAM, налаштування, SSO (зовнішній та власний IdP), безпека, вузли/`UpdateAgent` |

---

## 3. Зміст розділів

1. **[Обліковий запис, NOVUS•ID та автентифікація](account-and-auth.md)** — сторінка `/login` панелі, строки дії OIDC у `novus-id` (`2m`/`5m`/`24h`), портал облікового запису (`https://id.domain.com/account`), усі ендпоінти `/api/v1/account/*`, 10 резервних кодів відновлення, соціальні провайдери, застосунки OAuth2 самообслуговування (`0082`, точні правила БД і квота 10), `GoPasskeys.vue`, `GoAPIKeys.vue`, 5 вкладок профілю та SSH-ключі.
2. **[Ролі, дозволи та контроль доступу](roles-and-access.md)** — усі 7 попередньо заповнених ролей, точна таблиця успадкування, **повний каталог усіх 53 попередньо заповнених дозволів** (`0014`, `0029`, `0042`), попередження про пряме надання прав для `db_manager`, зіставлення `allowedPanelModules` (включно з `terminal`), динамічні групи політик OIM, правила VFS та HTTP `423 step_up_required`.
3. **[Огляд, моніторинг та IMS](overview-monitoring-ims.md)** — настроювана сітка дашборду, цілі/модальні вікна/діапазони валідації моніторингу (`interval_sec`, `timeout_ms`, порогові значення), конструктор сторінки статусу, публікація інцидентів, публічні віджети, цикли WAN, поля модальних вікон IMS і пояснення щодо заглушки `service-desk`.
4. **[Інфраструктура: вузли, Docker і вебсайти](infrastructure-workflows.md)** — екран вузлів, модальне вікно віддаленого встановлення через SSH/API, `NodeNetworkQuotaModal`, усі 7 вкладок `OsLifecycleModal`, `UpdateAgent`, 3-кроковий і 4-кроковий майстри Dockers (точні діапазони повзунків), усі 10 вкладок `ServerManage.vue`, **шлях інтерактивної консолі PTY (`InstanceConsole.vue`)**, Steam GSLT/Workshop, Preserving Reinstall, прапорці міжвузлового перенесення, 4 основні вкладки вебсайтів + 20 підвкладок керування + 6 підвкладок глобальних налаштувань, DNS/SSL/PHP-FPM/Supervisor і захист від конфліктів Nginx.
5. **[Ресурси: бази даних, файли та резервні копії](resources-workflows.md)** — 2 вкладки баз даних + Go-обгортка операцій `GoDatabases.vue` (валідація UUID/імені/TOTP, mTLS `restore/copy` + опитування статусу), багатовіконний робочий простір VFS-файлів, редактор Monaco, чанкове та пряме HTTPS-завантаження, хмарний провідник, ліміти архівів, SFTP (`:2022`), 4 вкладки резервних копій + 10 модальних вікон (Rclone Crypt Zero-Knowledge, межі зберігання, поля планів, компоненти надсилання) та `GoRestoreDrill.vue`.
6. **[Система та адміністрування](administration.md)** — каталог користувачів, черга запитів доступу, редактори ролей/політик/VFS в IAM, 2 вкладки планувальника + 3 модальні вікна + Script Hub, 9 вкладок налаштувань (`core`, `appearance`, `nomenclature`, `integrations`, `notifications`, `nodes`, `users`, `security`, `sso`) із точними числовими діапазонами, `SsoSettingsView.vue` / `ClientEditorModal.vue`, `enforce_panel_login`, `?local=1`, 3 вкладки безпеки (UFW/Fail2Ban/SSH) та **поведінка автономного `/terminal` (`pty_instance_required`)**.
7. **[Наскрізні сценарії](end-to-end-journeys.md)** — чотири повні покрокові інструкції: від чистого VPS до HTTPS-сайту, Docker-/ігровий сервер із Restore Drill, багатовузловий корпоративний SSO, а також відновлення після інциденту та ротація ключів.
