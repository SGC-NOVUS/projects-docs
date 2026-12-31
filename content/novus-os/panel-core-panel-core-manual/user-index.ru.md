---
id: user-guide-index
cluster: novus-os
category: panel-core-panel-core-manual
order: 10
status: active
version: 0.12.1-dev
title: Полное руководство пользователя NOVUS-OS
description: Исчерпывающее ролевое руководство пользователя, охватывающее каждый активный маршрут, группу навигации, элемент верхней панели, модальное окно, поле формы, правило валидации, границу прав доступа и оговорку в NOVUS-OS.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/user/index.md
managed_by: sync_private_docs
---
# Полное руководство пользователя NOVUS-OS

Это руководство документирует **каждый активный экран, вкладку, модальное окно, поле формы, правило клиентской валидации, бэкенд-эндпоинт, границу ролей и известную эксплуатационную оговорку** в **NOVUS-OS `0.12.1-dev`** (`agent-core` `v0.8.1-dev`, `installer` `v0.2.4-dev`, PostgreSQL `18`, встроенный интерфейс Vue 3.5 / Tailwind CSS 4.3).

Все имена хостов (`panel.domain.com`, `id.domain.com`, `node1.domain.com`, `node2.domain.com`, `site.domain.com`, `admin@domain.com`, `security@domain.com`) являются нейтральными заполнителями.

> **Примечание о встроенной Go-сборке:** когда `panel-core` собирает `core-go/web/dist` (`__NOVUS_INCLUDE_V11_MODULES__ = false`), три отложенных модуля v1.1 (**Боты** `/services/bots`, **Loader Studio** `/network/loader-studio` и **Редактор матриц** `/matrices`) исключаются как из `panelRegistry`, так и из боковой панели `AppShell.vue`.

---

## 1. Анатомия оболочки (`AppShell.vue`)

После аутентификации на `https://panel.domain.com/login` вы работаете внутри постоянной компоновки `AppShell.vue`, состоящей из **боковой панели**, **верхней служебной панели**, **рабочей области** и **глобальных модальных окон AppRoot**.

### Верхняя служебная панель (`<Teleport to="#panel-topbar">`)

| Элемент управления | Поведение и состояние | Базовый эндпоинт / событие |
| --- | --- | --- |
| **Переключатель сворачивания боковой панели** | Сворачивает/разворачивает панель навигации (автоматически сворачивается при ширине ниже `1024px`) | Локальное состояние UI |
| **Селектор узла** | Показывает список зарегистрированных узлов и сохраняет выбор в `localStorage['sgc.selected_node']`; рассылает событие `sgc:node-changed`, чтобы представления обновлялись немедленно | `GET /api/agents` |
| **Индикатор группы / маршрута** | Отображает активную группу навигации и заголовок экрана | Vue Router `meta.titleKey` |
| **Чипы области Dockers** | Отображаются только при `activeRoute === 'dockers'`; переключают между **Серверами** (`/dockers/servers`) и **Сервисами** (`/dockers/services`) | Vue Router |
| **Быстрый поиск (`Ctrl/Cmd+K`)** | Доступное с клавиатуры модальное окно для мгновенного перехода к маршрутам и действиям | Клиентский индекс |
| **Переключатель ИИ N.O.V.A.** | Открывает плавающий виджет ассистента (`nova:toggle`, `modules/Nova/components/NovaWidget.vue`) | `POST /api/v1/ai/nova/chat` *(возвращает `503 nova_not_configured`, если не настроен)* |
| **Кнопка обновления** | Отправляет сигнал обновления для перезагрузки активного экрана | Пользовательское событие |
| **Выпадающий список уведомлений** | Отображает 20 последних оповещений, завершений фоновых задач и событий узлов | `GET /api/dashboard/notifications?limit=20` |
| **Переключатель темы** | Переключает режимы Светлая / Тёмная / Системная (`localStorage['sgc.mode']`) | CSS `data-mode` |
| **Селектор языка** | Мгновенное переключение между **английским (`en`)**, **русским (`ru`)** и **украинским (`uk`)** (5 249 ключей, полный паритет) | Ленивый бандл `vue-i18n` |

### Навигация боковой панели (5 активных групп и точная карта маршрутов)

| Группа | Пункт | Канонический путь | Устаревшие редиректы | Область маршрута (`meta.requiredScopes`) | Руководство |
| --- | --- | --- | --- | --- | --- |
| **Обзор** | Дашборд | `/` | `/dashboard` | `dashboard:read` | [Обзор, мониторинг и IMS](overview-monitoring-ims.md) |
| **Обзор** | IMS / Service Desk | `/service-desk` | `/ims` | `ims:read` | [Обзор, мониторинг и IMS](overview-monitoring-ims.md) |
| **Обзор** | Мониторинг | `/monitoring` | — | `monitoring:read` | [Обзор, мониторинг и IMS](overview-monitoring-ims.md) |
| **Инфраструктура** | Узлы | `/nodes` | `/agents` | `agents:read` | [Инфраструктура: узлы, Docker и веб-сайты](infrastructure-workflows.md) |
| **Инфраструктура** | Dockers — Серверы | `/dockers/servers` | `/dockers`, `/servers` | `dockers:read` | [Инфраструктура: узлы, Docker и веб-сайты](infrastructure-workflows.md) |
| **Инфраструктура** | Управление сервером | `/dockers/servers/:id` | — | `dockers:read` | [Инфраструктура: узлы, Docker и веб-сайты](infrastructure-workflows.md) |
| **Инфраструктура** | Dockers — Сервисы | `/dockers/services` | `/services` | `dockers:read` | [Инфраструктура: узлы, Docker и веб-сайты](infrastructure-workflows.md) |
| **Инфраструктура** | Веб-сайты (Сеть) | `/network` | `/websites` | `websites:read` | [Инфраструктура: узлы, Docker и веб-сайты](infrastructure-workflows.md) |
| **Ресурсы** | Базы данных | `/databases` | — | `databases:read` | [Ресурсы: базы данных, файлы и резервные копии](resources-workflows.md) |
| **Ресурсы** | Файлы (VFS и облако) | `/files` | — | `files:read` | [Ресурсы: базы данных, файлы и резервные копии](resources-workflows.md) |
| **Ресурсы** | Резервные копии | `/backups` | — | `backups:read` | [Ресурсы: базы данных, файлы и резервные копии](resources-workflows.md) |
| **Система** | Пользователи и IAM | `/users` | — | `users:read` | [Система и администрирование](administration.md) |
| **Система** | Планировщик | `/scheduler` | — | `scheduler:read` | [Система и администрирование](administration.md) |
| **Администрирование** | Настройки | `/settings` | — | `settings:read` | [Система и администрирование](administration.md) |
| **Администрирование** | Безопасность | `/security` | — | `security:read` | [Система и администрирование](administration.md) |
| **Администрирование** | Терминал *(просмотрщик логов)* | `/terminal` | — | `terminal:read` | [Система и администрирование](administration.md) |
| *(Футер / меню пользователя)* | Профиль | `/profile` | — | Нет *(всегда доступен)* | [Аккаунт, NOVUS•ID и аутентификация](account-and-auth.md) |

### Футер боковой панели и диалог разблокировки с повышением привилегий (Step-Up)
- **Индикатор состояния:** показывает активное соединение с `novus-panel`.
- **Сводка идентификации:** отображает адрес электронной почты/имя пользователя и основную роль текущего сеанса.
- **Ссылка на профиль:** открывает `/profile`.
- **Кнопка выхода:** вызывает `POST /api/auth/logout` и очищает cookie `__Host-novus-session`.
- **Кнопки модулей, заблокированных требованием step-up:** если `/api/auth/permissions-manifest` помечает модуль в `stepUpModules` (в частности, `dashboard` для `access.dashboard.view` или `databases` для `platform.database.manage`), нажатие открывает нативный `<dialog>`, запрашивающий **6-значный код TOTP** (`pattern="[0-9]{6}"`, `maxlength="6"`, `required`), и отправляет `POST /api/auth/mfa/verify` с телом `{ "type": "totp", "payload": { "code": "123456" } }`.

### Глобальные корневые модальные окна (`App.vue`)
Два модальных окна уровня хоста постоянно смонтированы глобально, чтобы любой экран мог открывать их через события браузера:
- **Модальное окно жизненного цикла ОС** (`OsLifecycleModal.vue`, событие `novus:open-os-lifecycle`) — обновления, пакеты, снимки, политики, обслуживание, Ubuntu Pro, лицензирование.
- **Модальное окно сетевой квоты узла** (`NodeNetworkQuotaModal.vue`, событие `novus:open-network-quota`) — день расчётного цикла WAN, лимит квоты, переопределение интерфейса.

### Отложенные представления v1.1 (исключены из встроенной Go-сборки)
| Представление | Маршрут | Статус |
| --- | --- | --- |
| **Боты** | `/services/bots` (`/bots`, `/applications`, `/applications/bots`) | Fail-closed в Go (`audit-go-openapi` блокирует `/api/bots/telegram/*`) |
| **Loader Studio** | `/network/loader-studio` (`/loader`, `/apps`) | Fail-closed в Go (`audit-go-openapi` блокирует `/api/loader/*`) |
| **Редактор матриц** | `/matrices` | UI/API отложены (`audit-go-openapi` блокирует `/api/matrices*`); подписанный gRPC-интент `matrix.deploy` остаётся активным |

---

## 2. Быстрые стартовые маршруты по ролям

| Ваша роль | Начните здесь | Повседневные разделы |
| --- | --- | --- |
| **Конечный пользователь / клиент (`https://id.domain.com/account`)** | [Аккаунт, NOVUS•ID и аутентификация](account-and-auth.md) | Портал аккаунта, Passkeys, TOTP, сеансы, приложения OAuth2 самообслуживания (`0082`) |
| **Наблюдатель (`viewer`)** | [Роли и доступ](roles-and-access.md) → [Обзор, мониторинг и IMS](overview-monitoring-ims.md) | Дашборд, мониторинг, просмотр ресурсов в режиме чтения, профиль |
| **Оператор (`operator`) / `server_admin`** | [Инфраструктура](infrastructure-workflows.md) → [Ресурсы](resources-workflows.md) | Узлы, Dockers, веб-сайты/SSL, файлы/VFS, резервные копии, мониторинг, планировщик |
| **Администратор баз данных (`db_manager`)** | [Роли и доступ](roles-and-access.md) *(примечание о выдаче прав!)* → [Ресурсы](resources-workflows.md) | Базы данных (`/databases`), экспорты, mTLS `restore/copy` |
| **Администратор (`admin` / `global_admin` / `system_admin`)** | [Администрирование](administration.md) → [Сквозные сценарии](end-to-end-journeys.md) | Пользователи/IAM, настройки, SSO (внешний и собственный IdP), безопасность, узлы/`UpdateAgent` |

---

## 3. Оглавление глав

1. **[Аккаунт, NOVUS•ID и аутентификация](account-and-auth.md)** — страница `/login` панели, сроки действия OIDC в `novus-id` (`2m`/`5m`/`24h`), портал аккаунта (`https://id.domain.com/account`), все эндпоинты `/api/v1/account/*`, 10 резервных кодов восстановления, социальные провайдеры, приложения OAuth2 самообслуживания (`0082`, точные правила БД и квота 10), `GoPasskeys.vue`, `GoAPIKeys.vue`, 5 вкладок профиля и SSH-ключи.
2. **[Роли, разрешения и контроль доступа](roles-and-access.md)** — все 7 предзаполненных ролей, точная таблица наследования, **полный каталог всех 53 предзаполненных разрешений** (`0014`, `0029`, `0042`), предупреждение о прямой выдаче прав для `db_manager`, сопоставление `allowedPanelModules` (включая `terminal`), динамические группы политик OIM, правила VFS и HTTP `423 step_up_required`.
3. **[Обзор, мониторинг и IMS](overview-monitoring-ims.md)** — настраиваемая сетка дашборда, цели/модальные окна/диапазоны валидации мониторинга (`interval_sec`, `timeout_ms`, пороговые значения), конструктор страницы статуса, публикация инцидентов, публичные виджеты, циклы WAN, поля модальных окон IMS и пояснение по заглушке `service-desk`.
4. **[Инфраструктура: узлы, Docker и веб-сайты](infrastructure-workflows.md)** — экран узлов, модальное окно удалённой установки по SSH/API, `NodeNetworkQuotaModal`, все 7 вкладок `OsLifecycleModal`, `UpdateAgent`, 3-шаговый и 4-шаговый мастера Dockers (точные диапазоны ползунков), все 10 вкладок `ServerManage.vue`, **путь интерактивной консоли PTY (`InstanceConsole.vue`)**, Steam GSLT/Workshop, Preserving Reinstall, флаги межузлового переноса, 4 основные вкладки веб-сайтов + 20 подвкладок управления + 6 подвкладок глобальных настроек, DNS/SSL/PHP-FPM/Supervisor и защита от конфликтов Nginx.
5. **[Ресурсы: базы данных, файлы и резервные копии](resources-workflows.md)** — 2 вкладки баз данных + Go-обёртка операций `GoDatabases.vue` (валидация UUID/имени/TOTP, mTLS `restore/copy` + опрос статуса), многооконное рабочее пространство VFS-файлов, редактор Monaco, чанковая и прямая HTTPS-загрузка, облачный проводник, лимиты архивов, SFTP (`:2022`), 4 вкладки резервных копий + 10 модальных окон (Rclone Crypt Zero-Knowledge, границы хранения, поля планов, компоненты отправки) и `GoRestoreDrill.vue`.
6. **[Система и администрирование](administration.md)** — каталог пользователей, очередь запросов доступа, редакторы ролей/политик/VFS в IAM, 2 вкладки планировщика + 3 модальных окна + Script Hub, 9 вкладок настроек (`core`, `appearance`, `nomenclature`, `integrations`, `notifications`, `nodes`, `users`, `security`, `sso`) с точными числовыми диапазонами, `SsoSettingsView.vue` / `ClientEditorModal.vue`, `enforce_panel_login`, `?local=1`, 3 вкладки безопасности (UFW/Fail2Ban/SSH) и **поведение автономного `/terminal` (`pty_instance_required`)**.
7. **[Сквозные сценарии](end-to-end-journeys.md)** — четыре полных пошаговых руководства: от чистого VPS до HTTPS-сайта, Docker-/игровой сервер с Restore Drill, многоузловой корпоративный SSO, а также восстановление после инцидента и ротация ключей.
