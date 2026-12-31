---
id: user-infrastructure-workflows
cluster: novus-os
category: panel-core-panel-core-manual
order: 50
status: active
version: 0.12.1-dev
title: 'Інфраструктура: ноди, Docker і вебсайти'
description: 'Поекранний посібник із розділів Nodes (/nodes), OsLifecycleModal (усі 7 вкладок), NodeNetworkQuotaModal, UpdateAgent, майстрів Dockers і ServerManage.vue (усі 10 вкладок), інтерактивної консолі PTY, мережевих каналів, Steam і Websites (/network) з усіма 20 підвкладками керування, 6 глобальними підвкладками, SSL, PHP-FPM, Supervisor і захистом від конфліктів Nginx.'
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/user/infrastructure-workflows.md
managed_by: sync_private_docs
---
# Інфраструктура: ноди, Docker і вебсайти

Посібник охоплює групу розділів бічного меню **Інфраструктура**: **Ноди (`/nodes`)**, **Docker (`/dockers/servers`, `/dockers/servers/:id`, `/dockers/services`)** і **Вебсайти / Мережа (`/network`)**.

---

## 1. Ноди й агенти (`/nodes`, `NodesIndex.vue`)

Ноди — це хости Linux (`amd64` / `arm64`), на яких працює **`novus-agent` (`v0.8.1-dev`)**. Локальний агент основного хоста (`127.0.0.1:9443`) автоматично проходить попереднє спарювання за допомогою `novus-installer`.

### Додавання або встановлення віддаленої ноди

Підключити віддалену ноду можна або за **ручним токеном спарювання** (рекомендовано для суворого дотримання принципу найменших привілеїв), або через **модальне вікно віддаленого інсталятора (`openRemoteModal`)**:

#### Варіант A — ручний токен спарювання (рекомендовано)
1. Встановіть `novus-agent` на віддалений хост (див. `agent-core/docs/DEPLOYMENT.md`).
2. На віддаленому хості виконайте:
   ```bash
   sudo novus-agent generate-pairing-token --ttl-minutes 15
   ```
3. У розділі **Інфраструктура → Ноди → Додати ноду** вкажіть ім'я хоста (`node2.domain.com`), порт gRPC (`9443`), ім'я сервера TLS та одноразовий токен `npair_<uuidv7>_<b64>` (`POST /api/agents/register`).
4. Переконайтеся, що статус змінився на **`online`** (`agent_healthcheck_tick`).

#### Варіант B — модальне вікно віддаленого інсталятора (`openRemoteModal` → `/api/agents/install/remote`)
| Поле | Обмеження та примітки |
| --- | --- |
| `host`, `host_alias` | Ім'я хоста або IP (наприклад, `node2.domain.com`) і зрозуміла мітка |
| `ssh_user`, `ssh_port` | Діапазон портів **`1..65535`** (типово `22`) |
| `ssh_password` або `ssh_private_key` | Вікно вибору файлу приватного ключа приймає **`.pem`, `.key`, `.txt`** |
| `api_scheme`, `api_port`, `api_key` | Порт API агента **`1..65535`** |

Також доступні: **`openAliasModal`** (перейменування псевдоніма) і запуск локального встановлення агента (`/api/agents/install/local`).

### Модальне вікно мережевої квоти ноди (`NodeNetworkQuotaModal.vue`)
Доступне як із розділу **Ноди**, так і з **Дашборду** (`novus:open-network-quota`):
- **`quota_value`** (`number`, `min=1`, `step=1`) — місячна квота трафіку;
- **`billing_cycle_day`** (`number`, `min=1`, `max=31`) — день місяця, коли скидається облік;
- **`wan_interface_override`** — необов'язковий явний мережевий інтерфейс (наприклад, `eth0`, `ens3`).

### Модальне вікно життєвого циклу ОС (`OsLifecycleModal.vue`, 7 вкладок)
Відкривається через `novus:open-os-lifecycle` із картки будь-якої ноди:

| Вкладка | Можливості та ключові елементи керування |
| --- | --- |
| **`updates`** | Перегляд доступних оновлень ОС; перемикач `autoRebootAfterApply`; запуск майстра великого оновлення (`wizardSnapshotName`) |
| **`packages`** | Пошук встановлених пакетів (`dpkgSearch`, `searchQuery`) |
| **`snapshots`** | Створення (`snapshotFormName`, `snapshotFormDesc`), перегляд і відкат знімків ОС (`rollbackAutoReboot`) |
| **`policies`** | Налаштування `policyForm.maintenance_window_utc` і автоматичного обслуговування |
| **`maintenance`** | Запуск завдань діагностики та відновлення, а також перевірок обслуговування хоста |
| **`ubuntu_pro`** | Підключення та перегляд підписки Ubuntu Pro (`proToken`) |
| **`licensing`** | Перегляд стану ліцензування ноди (`NOVUS_LICENSE_ENFORCEMENT` типово `off`) |

### Перевірка релізів та оновлення агента (`UpdateAgent`)
1. Відкрийте потрібну ноду й натисніть **Перевірити оновлення** (`/api/agents/action` — опитує GitHub Releases репозиторію `SGC-NOVUS/agent`).
2. Підтвердьте сумісність (`panel-core` `0.12.1-dev` ↔ `agent-core` `v0.8.1-dev`).
3. Натисніть **Оновити агента**. `novus-agent` завантажує релізний бінарний файл і `checksums.txt`, перевіряє **SHA-256**, зберігає резервну копію `/usr/local/bin/novus-agent.bak`, замінює `/usr/local/bin/novus-agent` і коректно перезапускається (**контейнери, що працюють, не перериваються**).

### Мережева діагностика та відновлення хмарної мережі
- `/api/agents/network/diagnose` — виконує перевірку зв'язності ноди в реальному часі.
- `/api/agents/network/cloud/remediate/plan` — план виправлень **лише в режимі попереднього перегляду** (див. `agent-core/docs/NETWORK_GUEST_REMEDIATION_RUNBOOK.md` і `docs/manual/infrastructure/cloud_remediation_operator_compliance_runbook.md`).

---

## 2. Docker: сервери та сервіси (`/dockers/servers`, `/dockers/services`)

Обидва маршрути використовують спільний компонент `ServicesIndex.vue` (`InstancesPanelRuntimeCoreFeatureModule.vue`), різнячись перемикачами області у верхній панелі (**Сервери** для ігрових навантажень, **Сервіси** для застосунків і вебконтейнерів). Постійні дані завжди зберігаються в **`/var/lib/novus/volumes/{games,service,web}`** на цільовій ноді.

### Створення інстансу — обидва майстри й точні обмеження

#### Стандартний 3-кроковий майстер (`InstancesCreateWizardWindow.vue`, кроки `1..3`)
| Поле | Валідація / діапазон повзунка |
| --- | --- |
| **`cpu_pct`** | **`10..800`** (% від 1 vCPU; `100` = 1 ядро) |
| **`ram_mb`** | **`64..65536`** (МіБ) |
| **`disk_mb`** | **`0..102400`** (МіБ; `0` = без обмеження з боку панелі) |
| **`swap_mb`** | **`0..32768`** (МіБ) |
| **`id_segment_override`** | Необов'язковий користувацький сегмент публічного номенклатурного ID (`[A-Z0-9]{1,12}`) |
| **Порти** (`WizardNetworkCard.vue`) | Кожен порт **`1..65535`**; попередній перегляд розподілу через `GET /api/network-channels/preview-allocation` |

#### 4-кроковий майстер ігрового сервера (`ServerCreateWizard.vue`, кроки `1..4`)
Включає динамічну валідацію змінних матриці (`validateVarField`), вибір ноди (`WizardNodeCard.vue`), виділення мережевих каналів (`WizardNetworkCard.vue`), призначення власників (`WizardOwnersCard.vue`) і змінні середовища (`WizardVariablesCard.vue`).

### Керування наявним інстансом (`/dockers/servers/:id`, `ServerManage.vue` — 10 вкладок)

| Вкладка | Доступні дії | Ключові ендпоїнти |
| --- | --- | --- |
| **`overview`** | Керування живленням (`start`, `stop`, `restart`, `kill`), графіки CPU/RAM/мережі в реальному часі, віджет ігрового середовища (`InstanceGameRuntimeWidget.vue`), модальне вікно гравців (`InstancePlayersModal.vue`), перейменування | `/api/instances/power`, `/stats`, `/stream`, `/api/client/servers/settings/rename` |
| **`console`** | **Інтерактивний PTY-термінал (`InstanceConsole.vue`)** — видає одноразовий тікет і підключається через WebSocket! *(Використовуйте саме цю вкладку, а НЕ окремий `/terminal`.)* | `POST /api/instances/{nid}/pty-ticket` → `GET /ws/instances/{nid}/pty?ticket=...` |
| **`parameters`** | Параметри запуску, змінні середовища, перезбірка образу, токени Steam GSLT (`SteamGsltManagerModal.vue`) і колекції Workshop (`SteamWorkshopCreateModal.vue`, `SteamWorkshopSelectModal.vue`), завантаження іконки карти | `/api/instances/profile*`, `/api/steam/gslt/*`, `/api/steam/workshop/collections`, `/api/instances/map-icon/upload` |
| **`files`** | Ізольований файловий менеджер інстансу (`InstanceFiles.vue`) і виправлення прав файлових шлюзів | `/api/container-fs/{list,read,write,mkdir,delete}`, `/api/file-gateways/*` |
| **`databases`** | Бази даних інстансу (`InstanceDatabases.vue`): список, створення, видалення, скидання пароля | `/api/instances/databases*` |
| **`network`** | Призначений пул каналів (`InstanceNetworkManager.vue`, `InstanceNetworkTab.vue`), редагування портів (`_edit_port`), `user_id` (`min=1`), відкриття/закриття портів, обмін основного й резервного каналів | `/api/network-channels/*`, `/api/sites/ports/{open,close}` |
| **`backups`** | Знімки інстансу (`InstanceBackups.vue`): список, створення, блокування/розблокування, відновлення, видалення | `/api/backups/instance`, `/instance/restore`, `/delete` |
| **`schedule`** | Автоматичні cron-розклади живлення та дій (`InstanceSchedules.vue`, обробляються `instance_schedule_worker`) | `/api/instances/schedules*` |
| **`access`** | Делеговані субкористувачі (`InstanceUsers.vue`): надання та відкликання прав на конкретний інстанс | `/api/instances/subusers/{grant,revoke}` |
| **`settings`** | Ліміти ресурсів, залежності, Preserving Reinstall, перенесення між нодами, імпорт безгосподарних томів, видалення (`InstanceDeleteModal.vue`) | `/api/instances/update`, `/provision`, `/reinstall`, `/transfers/initiate`, `/delete` |

### Preserving Reinstall і перенесення між нодами
- **Preserving Reinstall (`NOVUS_AGENT_REINSTALL_EXECUTION_ENABLED=true` типово):** перезбирає середовище виконання контейнера, зберігаючи постійні томи користувача за допомогою надійних квитанцій (`reinstall_worker`). Якщо операція зависла у стані **`reconciling`**, перевірте `journalctl -u novus-panel` і `<dirname(state)>/reinstall-receipts`.
- **Перенесення між нодами:** запускається через `/api/instances/transfers/initiate`. **Важливо:** усі **8** прапорців `NOVUS_AGENT_INSTANCE_TRANSFER_*_ENABLED` на `novus-agent` і `NOVUS_INSTANCE_TRANSFER_*_ENABLED` на `novus-panel` типово мають значення **`false`** — спочатку явно увімкніть їх і на панелі, і на нодах, що беруть участь.

### Пул мережевих каналів (`/api/network-channels/*`)
Багаторазовий пул ендпоїнтів на кожній ноді (`ip`, `host_port`, `protocol`, `role`: `primary` \| `reserve` \| `client` \| `sourcetv`, `bind_scope`: `all` \| `game` \| `service` \| `web` \| `matrix`). Підтримує одиночне створення, пакетне створення за діапазоном, призначення, відв'язування, обмін основного й резервного каналів і попередній перегляд розподілу (`preview-allocation`).

> **Безгосподарні контейнери та неприв'язані томи:** використовуйте `/api/instances/adopt`, щоб прийняти наявні контейнери Docker до `panel_instances`, і `/api/instances/unbound-volumes`, щоб перевірити залишкові каталоги томів перед видаленням.

---

## 3. Вебсайти, Nginx, PHP-FPM і SSL (`/network`, `WebsitesIndex.vue`)

Керує як **контейнеризованими вебзастосунками** (`/var/lib/novus/volumes/web`, символічне посилання `/www/containers`), так і **класичними сайтами на рівні хоста** (`/www/sites`).

### 4 основні вкладки
| Вкладка | Компонент | Призначення |
| --- | --- | --- |
| **`sites`** | `WebsitesSitesTab.vue` | Список сайтів, стан працездатності, швидкі перемикачі, створення (`websites-create-site`), клонування (`websites-clone-site`), імпорт, журнали (`websites-site-logs`), редактор сирої конфігурації (`websites-config-editor`), глобальні налаштування (`websites-global-settings`) |
| **`dns`** | `WebsitesDnsTab.vue` | Інтеграція Cloudflare DNS (`dns.domain`, `dns.filterType`, пароль `dns.cfTokenInput`, `dns.form.{domain,type,content,proxied}` — `/api/sites/dns/*`) |
| **`ssl`** | `WebsitesSslTab.vue` | Інвентар сертифікатів, вікно подробиць (`websites-cert-details`), випуск Let's Encrypt HTTP-01 / Cloudflare DNS-01 / користувацьких PEM, `hstsEnabled`, **`renewDaysBefore`** (`14..30`), `tls_protocols` (`TLSv1.2`/`TLSv1.3`), `http2` |
| **`php`** | `WebsitesPhpTab.vue` | Версії PHP-FPM, керування пулами (`reload`, `restart`), редактор PHP INI (`websites-php-ini`) |

### Модальне вікно керування сайтом (`websites-manage-site`) — усі 20 підвкладок
`summary` · `domains` (псевдоніми) · `directories` (autoindex `enabled`/`exact_size`/`localtime`, індекс за замовчуванням) · `routing` · `rewrites` (пресети та власні правила) · `redirects` (збереження, перемикання та видалення 301/302) · `proxy` (маршрути зворотного проксі та очищення кешу) · `ssl` (прив'язка сертифіката й набір TLS) · `chain` (ланцюжок сертифікатів) · `access` (Basic Auth, захист від хотлінкінгу, заборона виконання, ліміти трафіку) · `backups` (створення, відновлення, завантаження та видалення резервних копій сайту) · `logs` (перегляд/очищення) · `raw` (пряма конфігурація vhost Nginx + ревізії/відкат/повернення) · `php` · `pool` · `modules` · `runtime` (Python і фонові застосунки Supervisor: `create-venv`, `env`, `install-deps`, `start`) · `core` (`maintenance`, `enabled`, `openBasedir`, `protectHidden`) · `error` (користувацькі сторінки помилок) · `danger` (скидання до типових значень / видалення).

### Модальне вікно глобальних налаштувань сайтів (`websites-global-settings`) — 6 підвкладок
`default_site` · `welcome_page` · `cdn_realip` · `php_cli` · `global_security` · `global_ssl`.

### Захист від конфліктів Nginx (`agent-core` `v0.8.1-dev+`)
Перед застосуванням або перезавантаженням будь-якої конфігурації (`nginx/test`, `nginx/reload`) модуль `conflicts.go` у `novus-agent` відхиляє:
- дубльований **`server_name`** на одному сокеті прослуховування;
- дубльований **`default_server`** на одному сокеті;
- імена **`limit_req_zone`**, що збігаються.

Якщо збереження відхилено, усуньте дублікати в `/etc/nginx/sites-enabled/` і `/etc/nginx/conf.d/` та повторіть спробу.

> **Автоподовження ACME:** сертифікати подовжуються автоматично кожні **12 годин** через `agent-core/pkg/acme`, коли увімкнено параметр `ssl/auto-renew`.
