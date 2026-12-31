---
id: knowledge-base-faq
cluster: novus-os
category: panel-core-panel-core-knowledge-base
order: 30
status: active
version: 0.12.1-dev
title: "Часто задаваемые вопросы (FAQ)"
description: "Подробный FAQ по ролям, охватывающий архитектуру, установку, NOVUS-ID OIDC, роли, Terminal/PTY, Docker/игровые серверы, сайты/SSL, базы данных, файлы/VFS, резервные копии, модули и DR."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/knowledge-base/faq.md
managed_by: sync_private_docs
---
# Часто задаваемые вопросы (FAQ)

## Общие вопросы и архитектура

**Требуются ли для работы NOVUS-OS во время выполнения PHP или Node.js?**  
Нет. Начиная с `f68b3b8`, `panel-core` работает как два бинарных файла Go (`novus-panel` и `novus-id`) со встроенными SPA на Vue 3.5. Node.js 26 нужен строго на этапе сборки. Файлы PHP, оставшиеся в `SGC-NOVUS/modules/modules/*/src/Backend/`, являются устаревшими справочными артефактами.

**Почему `panel-core`, `agent-core` и `installer` находятся в разных репозиториях?**  
Изоляция радиуса поражения по принципу наименьших привилегий: `panel-core` отвечает за аутентификацию, политики, БД и UI («мозг»), `agent-core` — за привилегированное выполнение на хосте («руки и ноги»), а `installer` является эфемерным загрузчиком, который завершает работу и удаляет себя после установки.

**Можно ли переопределить перенаправление корня `/` в `novus-id`?**  
Да — задайте `NOVUS_ID_PUBLIC_SITE` в `/etc/novus/secrets/novus-id.env`, указав URL вашего публичного портала.

## Установка (`novus-installer`)

**Почему установщик назначил `NID-0000000` роль `global_admin` вместо `system_admin`?**  
`system_admin` требует предварительно зарегистрированного ключа доступа WebAuthn Passkey (`identity_mfa_unavailable`). Использование `global_admin` позволяет войти с начальным паролем, подключить TOTP и Passkeys, а затем безопасно повысить права или делегировать их.

**Почему шаг 16 завершился с ошибкой `legacy_php_bootstrap_removed`?**  
В `v0.2.4-dev` режим восстановления (Restore), Security Entrance / интеграции во время начальной загрузки и Cloudflare KMS всё ещё вызывают удалённый PHP-помощник. Выберите **Fresh Install**, **`tier1_hybrid_auto_unseal`** и оставьте необязательные интеграции пустыми; настройте их внутри `novus-panel` после запуска.

**Как сохранить начальный пароль (bootstrap password)?**  
Нажмите **Download TXT** во время установки или на экране **Success**, чтобы сохранить `novus-credentials.txt`. При утере выполните `novus-id recover-panel-password NID-0000000` на хосте через `/var/run/postgresql:5432`.

**Поддерживает ли `novus-installer` автоматическую установку через CLI или `--uninstall`?**  
Нет — доступны только флаги `--listen`, `--dev`, `--dry-run` и `--version`. Для ручного удаления следуйте `installer/docs/ROLLBACK.md`.

## Учётные записи, OIDC и роли

**Существует ли системная роль `reseller`, `manager`, `support` или `client`?**  
Нет. 7 предзагруженных ролей в `0014` — это `viewer`, `operator`, `server_admin`, `db_manager`, `admin`, `global_admin` и `system_admin`. Используйте `server_admin`, `db_manager` *(после явного назначения разрешений!)* или подпользователей на уровне экземпляра (`/dockers/servers/:id` → **Access**).

**Почему пользователь с только что назначенной ролью `db_manager` не может сразу управлять базами данных?**  
В `0014_novus_id_iam_vfs_baseline_pg18.sql` и `0042` роль `db_manager` наследует `viewer` и изначально имеет **ноль прямых привилегий в `role_permissions`**. Явно назначьте `platform.database.manage`, `platform.database.backup.export` и/или `platform.database.backup.restore` через **System → Users → IAM**.

**Сколько живут коды и токены OIDC в `novus-id`?**  
Код авторизации: **`2 minutes`**. Access-токен: **`5 minutes`**. Refresh-токен: **`24 hours`**. Подписываются алгоритмом `RS256` + `PKCE S256`.

**Сколько пользовательских приложений OAuth2 может создать обычный пользователь (`0082`)?**  
До **`10`** собственных приложений (`nid_app_...` / `nsec_...`, bcrypt cost 10, максимум **8 Redirect URI только по HTTPS**, без userinfo/`#fragment`, фиксированный тип `confidential`, `is_trusted=false`).

**Сколько кодов восстановления генерируется для TOTP?**  
**10** одноразовых кодов формата `XXXX-XXXX` (алфавит `ABCDEFGHJKLMNPQRSTUVWXYZ23456789`).

**Почему `GET https://id.domain.com/health` возвращает `404`?**  
Намеренная мера безопасности в Nginx. Опрашивайте `http://127.0.0.1:18086/health` локально по SSH.

**Меня заблокировало из-за `enforce_panel_login` — как восстановить доступ?**  
Перейдите на **`https://panel.domain.com/login?local=1`**. Если в `/etc/novus/secrets/novus-panel.env` установлено `NOVUS_SSO_ONLY=true`, измените значение на `false` и перезапустите `novus-panel`.

**Что означает HTTP `423 step_up_required`?**  
Действие требует свежей проверки 6-значным кодом TOTP. Пройдите проверку в модальном окне (`POST /api/auth/mfa/verify`) и повторите запрос.

## Терминал, серверы, сайты, базы данных и файлы

**Почему автономный раздел `/terminal` возвращает `pty_instance_required`?**  
В `0.12.1-dev` страница `/terminal` (`TerminalIndex.vue`) работает только как боковая панель просмотра журналов (`buildSocketUrl()` возвращает `null`). Чтобы открыть интерактивную PTY-консоль, перейдите в **Infrastructure → Dockers → Servers → `<server>` → Console** (`InstanceConsole.vue`).

**Можно ли открыть SSH-оболочку на порту `2022`?**  
Нет. Слушатель `novus-agent` на порту `:2022` работает **только для SFTP** — обработчики оболочки (shell) и `exec` намеренно отключены.

**Почему не запустился перенос экземпляра между узлами?**  
Все 8 флагов `NOVUS_AGENT_INSTANCE_TRANSFER_*_ENABLED` в `novus-agent` и `NOVUS_INSTANCE_TRANSFER_*_ENABLED` в `novus-panel` по умолчанию имеют значение **`false`**. Сначала явно включите их на обеих сторонах.

**Нужна ли MariaDB для работы `panel-core`?**  
Нет. Данные Control-Plane хранятся строго в **PostgreSQL 18** (`novus_os`, `novus_id`, `novus_sd`). `PAYLOAD_DB_*` (MariaDB) является опциональной для размещаемых клиентских баз данных.

**Почему два файла миграций имеют общий префикс `0024_`?**  
Исторически `0024_novus_os_vfs_upload_sessions_pg18.sql` и `0024_panel_backup_artifacts_pg18.sql` используют один префикс. Обе миграции идемпотентны и корректно применяются скриптом `deploy/migrate-postgres.sh`.

**Почему Nginx отклонил изменение конфигурации сайта в `v0.8.1-dev`?**  
Новая защита от конфликтов (`conflicts.go`) блокирует дублирующиеся `server_name`, дублирующиеся `default_server` и пересекающиеся имена `limit_req_zone` в `/etc/nginx/sites-enabled/` и `/etc/nginx/conf.d/`.

**Какие ограничения на архивы и загрузку действуют в разделе «Файлы» (`/files`)?**  
Загрузка через прокси Nginx по умолчанию: `64 MiB`. Чанковая загрузка: фрагменты по `4 MiB` до `10 GiB` (TTL 2 часа). Прямая потоковая загрузка на агент: обходит Nginx, если заданы все 4 переменные `NOVUS_AGENT_UPLOAD_*`. Распаковка/сжатие архивов: архив до `512 MiB`, `10,000` записей, один файл до `1 GiB`, суммарный распакованный размер до `4 GiB`.

**Почему разделы `Bots`, `Loader Studio` и `Matrices Editor` отсутствуют в боковом меню?**  
Это отложенные модули v1.1, исключённые из `core-go/web/dist` (`__NOVUS_INCLUDE_V11_MODULES__ = false`) и заблокированные проверкой `audit-go-openapi -strict`. *(Примечание: намерение агента gRPC `matrix.deploy` по-прежнему работает.)*

**Почему `POST /api/v1/ai/nova/chat` возвращает `503 nova_not_configured`?**  
Значение по умолчанию по принципу fail-closed, когда `ai.nova_endpoint` и `ai.nova_api_key` не заданы в разделе **Settings → Integrations**.

## Резервные копии, модули, обновления и безопасность

**Как изменить лимиты CPU/RAM для `novus-agent`?**  
Измените `NOVUS_AGENT_RESOURCE_PROFILE` (`tiny`, `standard`, `performance`) в `/etc/novus/novus-agent.env` (используется drop-in файлом systemd `20-resource-profile.conf`, а не бинарным файлом Go) и выполните `sudo systemctl daemon-reload && sudo systemctl restart novus-agent`.

**Как безопасно обновить `novus-agent`?**  
Откройте **Infrastructure → Nodes → Check for Updates → Update Agent** (`UpdateAgent` сверяет SHA-256 с `checksums.txt`, сохраняет `/usr/local/bin/novus-agent.bak` и чисто перезапускает службу без остановки контейнеров).

**Почему в `modules/registry/index.json` для каждого модуля указана версия `1.0.0`?**  
Файл `registry/index.json` датирован `2026-11-07` и не пересобирался / не переподписывался после повышения версий модулей (`1.1.0`, `1.1.1`, `1.2.0`). Проверенные различия между файлами на диске и реестром см. в `docs/technical-spec.md` каждого модуля.

**Почему `service-desk` отмечен как заглушка, если `/service-desk` работает в панели?**  
Отдельный плагин `modules/modules/service-desk` пуст (0 файлов UI, 0 маршрутов). Рабочий маршрут панели `/service-desk` обслуживается напрямую встроенным Go-доменом **`ims`** в `panel-core`.

**Включена ли по умолчанию проверка лицензии Ed25519?**  
Нет. `NOVUS_LICENSE_ENFORCEMENT` по умолчанию имеет значение `off` как в `panel-core`, так и в `agent-core`.
