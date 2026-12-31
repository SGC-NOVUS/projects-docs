---
id: user-infrastructure-workflows
cluster: novus-os
category: panel-core-panel-core-manual
order: 50
status: active
version: 0.12.1-dev
title: 'Инфраструктура: ноды, Docker и веб-сайты'
description: 'Поэкранное руководство по разделам Nodes (/nodes), OsLifecycleModal (все 7 вкладок), NodeNetworkQuotaModal, UpdateAgent, мастерам Dockers и ServerManage.vue (все 10 вкладок), интерактивной консоли PTY, сетевым каналам, Steam и Websites (/network) со всеми 20 подвкладками управления, 6 глобальными подвкладками, SSL, PHP-FPM, Supervisor и защитой от конфликтов Nginx.'
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/user/infrastructure-workflows.md
managed_by: sync_private_docs
---
# Инфраструктура: ноды, Docker и веб-сайты

Руководство охватывает группу разделов бокового меню **Инфраструктура**: **Ноды (`/nodes`)**, **Docker (`/dockers/servers`, `/dockers/servers/:id`, `/dockers/services`)** и **Веб-сайты / Сеть (`/network`)**.

---

## 1. Ноды и агенты (`/nodes`, `NodesIndex.vue`)

Ноды — это хосты Linux (`amd64` / `arm64`), на которых запущен **`novus-agent` (`v0.8.1-dev`)**. Локальный агент основного хоста (`127.0.0.1:9443`) предварительно сопрягается автоматически с помощью `novus-installer`.

### Добавление или установка удалённой ноды

Подключить удалённую ноду можно либо с помощью **ручного токена сопряжения** (рекомендуется для строгого соблюдения принципа наименьших привилегий), либо через **модальное окно удалённого установщика (`openRemoteModal`)**:

#### Вариант A — ручной токен сопряжения (рекомендуется)
1. Установите `novus-agent` на удалённый хост (см. `agent-core/docs/DEPLOYMENT.md`).
2. На удалённом хосте выполните:
   ```bash
   sudo novus-agent generate-pairing-token --ttl-minutes 15
   ```
3. В разделе **Инфраструктура → Ноды → Добавить ноду** укажите имя хоста (`node2.domain.com`), порт gRPC (`9443`), имя сервера TLS и одноразовый токен `npair_<uuidv7>_<b64>` (`POST /api/agents/register`).
4. Убедитесь, что статус перешёл в **`online`** (`agent_healthcheck_tick`).

#### Вариант B — модальное окно удалённого установщика (`openRemoteModal` → `/api/agents/install/remote`)
| Поле | Ограничения и примечания |
| --- | --- |
| `host`, `host_alias` | Имя хоста или IP (например, `node2.domain.com`) и понятная метка |
| `ssh_user`, `ssh_port` | Диапазон портов **`1..65535`** (по умолчанию `22`) |
| `ssh_password` или `ssh_private_key` | Окно выбора файла закрытого ключа принимает **`.pem`, `.key`, `.txt`** |
| `api_scheme`, `api_port`, `api_key` | Порт API агента **`1..65535`** |

Также доступны: **`openAliasModal`** (переименование отображаемого псевдонима) и запуск локальной установки агента (`/api/agents/install/local`).

### Модальное окно сетевой квоты ноды (`NodeNetworkQuotaModal.vue`)
Доступно как из раздела **Ноды**, так и с **Дашборда** (`novus:open-network-quota`):
- **`quota_value`** (`number`, `min=1`, `step=1`) — месячная квота трафика;
- **`billing_cycle_day`** (`number`, `min=1`, `max=31`) — день месяца, в который сбрасывается учёт;
- **`wan_interface_override`** — необязательный явный сетевой интерфейс (например, `eth0`, `ens3`).

### Модальное окно жизненного цикла ОС (`OsLifecycleModal.vue`, 7 вкладок)
Открывается через `novus:open-os-lifecycle` с карточки любой ноды:

| Вкладка | Возможности и ключевые элементы управления |
| --- | --- |
| **`updates`** | Просмотр доступных обновлений ОС; переключатель `autoRebootAfterApply`; запуск мастера крупного обновления (`wizardSnapshotName`) |
| **`packages`** | Поиск установленных пакетов (`dpkgSearch`, `searchQuery`) |
| **`snapshots`** | Создание (`snapshotFormName`, `snapshotFormDesc`), просмотр и откат снимков ОС (`rollbackAutoReboot`) |
| **`policies`** | Настройка `policyForm.maintenance_window_utc` и автоматического обслуживания |
| **`maintenance`** | Запуск задач диагностики и восстановления, а также проверок обслуживания хоста |
| **`ubuntu_pro`** | Привязка и просмотр подписки Ubuntu Pro (`proToken`) |
| **`licensing`** | Просмотр состояния лицензирования ноды (`NOVUS_LICENSE_ENFORCEMENT` по умолчанию `off`) |

### Проверка релизов и обновление агента (`UpdateAgent`)
1. Откройте нужную ноду и нажмите **Проверить обновления** (`/api/agents/action` — опрашивает GitHub Releases репозитория `SGC-NOVUS/agent`).
2. Подтвердите совместимость (`panel-core` `0.12.1-dev` ↔ `agent-core` `v0.8.1-dev`).
3. Нажмите **Обновить агента**. `novus-agent` загружает релизный бинарный файл и `checksums.txt`, проверяет **SHA-256**, сохраняет резервную копию `/usr/local/bin/novus-agent.bak`, заменяет `/usr/local/bin/novus-agent` и корректно перезапускается (**работающие контейнеры не прерываются**).

### Сетевая диагностика и восстановление облачной сети
- `/api/agents/network/diagnose` — выполняет проверку связности ноды в реальном времени.
- `/api/agents/network/cloud/remediate/plan` — план исправлений **только в режиме предпросмотра** (см. `agent-core/docs/NETWORK_GUEST_REMEDIATION_RUNBOOK.md` и `docs/manual/infrastructure/cloud_remediation_operator_compliance_runbook.md`).

---

## 2. Docker: серверы и сервисы (`/dockers/servers`, `/dockers/services`)

Оба маршрута используют общий компонент `ServicesIndex.vue` (`InstancesPanelRuntimeCoreFeatureModule.vue`), различаясь переключателями области в верхней панели (**Серверы** для игровых нагрузок, **Сервисы** для приложений и веб-контейнеров). Постоянные данные всегда хранятся в **`/var/lib/novus/volumes/{games,service,web}`** на целевой ноде.

### Создание инстанса — оба мастера и точные ограничения

#### Стандартный 3-шаговый мастер (`InstancesCreateWizardWindow.vue`, шаги `1..3`)
| Поле | Валидация / диапазон ползунка |
| --- | --- |
| **`cpu_pct`** | **`10..800`** (% от 1 vCPU; `100` = 1 ядро) |
| **`ram_mb`** | **`64..65536`** (МиБ) |
| **`disk_mb`** | **`0..102400`** (МиБ; `0` = без ограничения со стороны панели) |
| **`swap_mb`** | **`0..32768`** (МиБ) |
| **`id_segment_override`** | Необязательный пользовательский сегмент публичного номенклатурного ID (`[A-Z0-9]{1,12}`) |
| **Порты** (`WizardNetworkCard.vue`) | Каждый порт **`1..65535`**; предпросмотр распределения через `GET /api/network-channels/preview-allocation` |

#### 4-шаговый мастер игрового сервера (`ServerCreateWizard.vue`, шаги `1..4`)
Включает динамическую валидацию переменных матрицы (`validateVarField`), выбор ноды (`WizardNodeCard.vue`), выделение сетевых каналов (`WizardNetworkCard.vue`), назначение владельцев (`WizardOwnersCard.vue`) и переменные окружения (`WizardVariablesCard.vue`).

### Управление существующим инстансом (`/dockers/servers/:id`, `ServerManage.vue` — 10 вкладок)

| Вкладка | Доступные действия | Ключевые эндпоинты |
| --- | --- | --- |
| **`overview`** | Управление питанием (`start`, `stop`, `restart`, `kill`), графики CPU/RAM/сети в реальном времени, виджет игрового окружения (`InstanceGameRuntimeWidget.vue`), модальное окно игроков (`InstancePlayersModal.vue`), переименование | `/api/instances/power`, `/stats`, `/stream`, `/api/client/servers/settings/rename` |
| **`console`** | **Интерактивный PTY-терминал (`InstanceConsole.vue`)** — выпускает одноразовый тикет и подключается по WebSocket! *(Используйте именно эту вкладку, а НЕ отдельный `/terminal`.)* | `POST /api/instances/{nid}/pty-ticket` → `GET /ws/instances/{nid}/pty?ticket=...` |
| **`parameters`** | Параметры запуска, переменные окружения, пересборка образа, токены Steam GSLT (`SteamGsltManagerModal.vue`) и коллекции Workshop (`SteamWorkshopCreateModal.vue`, `SteamWorkshopSelectModal.vue`), загрузка иконки карты | `/api/instances/profile*`, `/api/steam/gslt/*`, `/api/steam/workshop/collections`, `/api/instances/map-icon/upload` |
| **`files`** | Изолированный файловый менеджер инстанса (`InstanceFiles.vue`) и исправление прав файловых шлюзов | `/api/container-fs/{list,read,write,mkdir,delete}`, `/api/file-gateways/*` |
| **`databases`** | Базы данных инстанса (`InstanceDatabases.vue`): список, создание, удаление, сброс пароля | `/api/instances/databases*` |
| **`network`** | Назначенный пул каналов (`InstanceNetworkManager.vue`, `InstanceNetworkTab.vue`), редактирование портов (`_edit_port`), `user_id` (`min=1`), открытие/закрытие портов, обмен основного и резервного каналов | `/api/network-channels/*`, `/api/sites/ports/{open,close}` |
| **`backups`** | Снимки инстанса (`InstanceBackups.vue`): список, создание, блокировка/разблокировка, восстановление, удаление | `/api/backups/instance`, `/instance/restore`, `/delete` |
| **`schedule`** | Автоматические cron-расписания питания и действий (`InstanceSchedules.vue`, обрабатываются `instance_schedule_worker`) | `/api/instances/schedules*` |
| **`access`** | Делегированные субпользователи (`InstanceUsers.vue`): выдача и отзыв прав на конкретный инстанс | `/api/instances/subusers/{grant,revoke}` |
| **`settings`** | Лимиты ресурсов, зависимости, Preserving Reinstall, перенос между нодами, импорт бесхозных томов, удаление (`InstanceDeleteModal.vue`) | `/api/instances/update`, `/provision`, `/reinstall`, `/transfers/initiate`, `/delete` |

### Preserving Reinstall и перенос между нодами
- **Preserving Reinstall (`NOVUS_AGENT_REINSTALL_EXECUTION_ENABLED=true` по умолчанию):** пересобирает среду выполнения контейнера, сохраняя постоянные тома пользователя с помощью надёжных квитанций (`reinstall_worker`). Если операция зависла в состоянии **`reconciling`**, проверьте `journalctl -u novus-panel` и `<dirname(state)>/reinstall-receipts`.
- **Перенос между нодами:** запускается через `/api/instances/transfers/initiate`. **Важно:** все **8** флагов `NOVUS_AGENT_INSTANCE_TRANSFER_*_ENABLED` на `novus-agent` и `NOVUS_INSTANCE_TRANSFER_*_ENABLED` на `novus-panel` по умолчанию имеют значение **`false`** — сначала явно включите их и на панели, и на участвующих нодах.

### Пул сетевых каналов (`/api/network-channels/*`)
Переиспользуемый пул эндпоинтов на каждой ноде (`ip`, `host_port`, `protocol`, `role`: `primary` \| `reserve` \| `client` \| `sourcetv`, `bind_scope`: `all` \| `game` \| `service` \| `web` \| `matrix`). Поддерживает одиночное создание, пакетное создание по диапазону, назначение, отвязку, обмен основного и резервного каналов и предпросмотр распределения (`preview-allocation`).

> **Бесхозные контейнеры и непривязанные тома:** используйте `/api/instances/adopt`, чтобы принять существующие контейнеры Docker в `panel_instances`, и `/api/instances/unbound-volumes`, чтобы проверить оставшиеся каталоги томов перед удалением.

---

## 3. Веб-сайты, Nginx, PHP-FPM и SSL (`/network`, `WebsitesIndex.vue`)

Управляет как **контейнеризованными веб-приложениями** (`/var/lib/novus/volumes/web`, символическая ссылка `/www/containers`), так и **классическими сайтами на уровне хоста** (`/www/sites`).

### 4 основные вкладки
| Вкладка | Компонент | Назначение |
| --- | --- | --- |
| **`sites`** | `WebsitesSitesTab.vue` | Список сайтов, статус работоспособности, быстрые переключатели, создание (`websites-create-site`), клонирование (`websites-clone-site`), импорт, журналы (`websites-site-logs`), редактор сырой конфигурации (`websites-config-editor`), глобальные настройки (`websites-global-settings`) |
| **`dns`** | `WebsitesDnsTab.vue` | Интеграция Cloudflare DNS (`dns.domain`, `dns.filterType`, пароль `dns.cfTokenInput`, `dns.form.{domain,type,content,proxied}` — `/api/sites/dns/*`) |
| **`ssl`** | `WebsitesSslTab.vue` | Инвентарь сертификатов, окно подробностей (`websites-cert-details`), выпуск Let's Encrypt HTTP-01 / Cloudflare DNS-01 / пользовательских PEM, `hstsEnabled`, **`renewDaysBefore`** (`14..30`), `tls_protocols` (`TLSv1.2`/`TLSv1.3`), `http2` |
| **`php`** | `WebsitesPhpTab.vue` | Версии PHP-FPM, управление пулами (`reload`, `restart`), редактор PHP INI (`websites-php-ini`) |

### Модальное окно управления сайтом (`websites-manage-site`) — все 20 подвкладок
`summary` · `domains` (псевдонимы) · `directories` (autoindex `enabled`/`exact_size`/`localtime`, индекс по умолчанию) · `routing` · `rewrites` (пресеты и пользовательские правила) · `redirects` (сохранение, переключение и удаление 301/302) · `proxy` (маршруты обратного прокси и сброс кэша) · `ssl` (привязка сертификата и набор TLS) · `chain` (цепочка сертификатов) · `access` (Basic Auth, защита от хотлинкинга, запрет исполнения, лимиты трафика) · `backups` (создание, восстановление, скачивание и удаление резервных копий сайта) · `logs` (просмотр/очистка) · `raw` (прямая конфигурация vhost Nginx + ревизии/откат/возврат) · `php` · `pool` · `modules` · `runtime` (Python и фоновые приложения Supervisor: `create-venv`, `env`, `install-deps`, `start`) · `core` (`maintenance`, `enabled`, `openBasedir`, `protectHidden`) · `error` (пользовательские страницы ошибок) · `danger` (сброс к значениям по умолчанию / удаление).

### Модальное окно глобальных настроек сайтов (`websites-global-settings`) — 6 подвкладок
`default_site` · `welcome_page` · `cdn_realip` · `php_cli` · `global_security` · `global_ssl`.

### Защита от конфликтов Nginx (`agent-core` `v0.8.1-dev+`)
Перед применением или перезагрузкой любой конфигурации (`nginx/test`, `nginx/reload`) модуль `conflicts.go` в `novus-agent` отклоняет:
- дублирующийся **`server_name`** на одном сокете прослушивания;
- дублирующийся **`default_server`** на одном сокете;
- совпадающие имена **`limit_req_zone`**.

Если сохранение отклонено, устраните дубликаты в `/etc/nginx/sites-enabled/` и `/etc/nginx/conf.d/` и повторите попытку.

> **Автопродление ACME:** сертификаты продлеваются автоматически каждые **12 часов** через `agent-core/pkg/acme`, когда включён параметр `ssl/auto-renew`.
