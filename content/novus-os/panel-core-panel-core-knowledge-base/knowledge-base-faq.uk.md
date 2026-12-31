---
id: knowledge-base-faq
cluster: novus-os
category: panel-core-panel-core-knowledge-base
order: 30
status: active
version: 0.12.1-dev
title: "Поширені запитання (FAQ)"
description: "Детальний FAQ за ролями, що охоплює архітектуру, встановлення, NOVUS-ID OIDC, ролі, Terminal/PTY, Docker/ігрові сервери, вебсайти/SSL, бази даних, файли/VFS, резервні копії, модулі та DR."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/knowledge-base/faq.md
managed_by: sync_private_docs
---
# Поширені запитання (FAQ)

## Загальні питання та архітектура

**Чи потрібні для роботи NOVUS-OS під час виконання PHP або Node.js?**  
Ні. Починаючи з `f68b3b8`, `panel-core` працює як два бінарні файли Go (`novus-panel` і `novus-id`) із вбудованими SPA на Vue 3.5. Node.js 26 потрібен суто на етапі збирання. Файли PHP, що залишилися в `SGC-NOVUS/modules/modules/*/src/Backend/`, є застарілими довідковими артефактами.

**Чому `panel-core`, `agent-core` та `installer` розміщено в окремих репозиторіях?**  
Ізоляція радіуса ураження за принципом найменших привілеїв: `panel-core` відповідає за автентифікацію, політики, БД та UI («мозок»), `agent-core` — за привілейоване виконання на хості («руки й ноги»), а `installer` є ефемерним завантажувачем, який завершує роботу й видаляє сам себе після встановлення.

**Чи можна перевизначити перенаправлення кореня `/` у `novus-id`?**  
Так — задайте `NOVUS_ID_PUBLIC_SITE` у `/etc/novus/secrets/novus-id.env`, вказавши URL вашого публічного порталу.

## Встановлення (`novus-installer`)

**Чому інсталятор призначив `NID-0000000` роль `global_admin` замість `system_admin`?**  
`system_admin` вимагає попередньо зареєстрованого ключа доступу WebAuthn Passkey (`identity_mfa_unavailable`). Використання `global_admin` дозволяє увійти з початковим паролем, підключити TOTP та Passkeys, а потім безпечно підвищити або делегувати права.

**Чому крок 16 завершився з помилкою `legacy_php_bootstrap_removed`?**  
У `v0.2.4-dev` режим відновлення (Restore), Security Entrance / інтеграції під час початкового розгортання та Cloudflare KMS досі викликають видалений PHP-помічник. Оберіть **Fresh Install**, **`tier1_hybrid_auto_unseal`** і залиште необов'язкові інтеграції порожніми; налаштуйте їх усередині `novus-panel` після запуску.

**Як зберегти початковий пароль (bootstrap password)?**  
Натисніть **Download TXT** під час встановлення або на екрані **Success**, щоб зберегти `novus-credentials.txt`. У разі втрати виконайте `novus-id recover-panel-password NID-0000000` на хості через `/var/run/postgresql:5432`.

**Чи підтримує `novus-installer` автоматичне встановлення через CLI або `--uninstall`?**  
Ні — доступні лише прапорці `--listen`, `--dev`, `--dry-run` і `--version`. Для ручного видалення дотримуйтеся `installer/docs/ROLLBACK.md`.

## Облікові записи, OIDC та ролі

**Чи існує системна роль `reseller`, `manager`, `support` або `client`?**  
Ні. 7 попередньо створених ролей у `0014` — це `viewer`, `operator`, `server_admin`, `db_manager`, `admin`, `global_admin` і `system_admin`. Використовуйте `server_admin`, `db_manager` *(після явного призначення дозволів!)* або підкористувачів на рівні екземпляра (`/dockers/servers/:id` → **Access**).

**Чому користувач із щойно призначеною роллю `db_manager` не може одразу керувати базами даних?**  
У `0014_novus_id_iam_vfs_baseline_pg18.sql` та `0042` роль `db_manager` успадковує `viewer` і спочатку має **нуль прямих привілеїв у `role_permissions`**. Явно призначте `platform.database.manage`, `platform.database.backup.export` та/або `platform.database.backup.restore` через **System → Users → IAM**.

**Скільки діють коди та токени OIDC у `novus-id`?**  
Код авторизації: **`2 minutes`**. Access-токен: **`5 minutes`**. Refresh-токен: **`24 hours`**. Підписуються алгоритмом `RS256` + `PKCE S256`.

**Скільки користувацьких застосунків OAuth2 може створити звичайний користувач (`0082`)?**  
До **`10`** власних застосунків (`nid_app_...` / `nsec_...`, bcrypt cost 10, максимум **8 Redirect URI лише HTTPS**, без userinfo/`#fragment`, фіксований тип `confidential`, `is_trusted=false`).

**Скільки кодів відновлення генерується для TOTP?**  
**10** одноразових кодів формату `XXXX-XXXX` (алфавіт `ABCDEFGHJKLMNPQRSTUVWXYZ23456789`).

**Чому `GET https://id.domain.com/health` повертає `404`?**  
Навмисний захід безпеки в Nginx. Опитуйте `http://127.0.0.1:18086/health` локально через SSH.

**Я заблокував собі доступ через `enforce_panel_login` — як відновити його?**  
Перейдіть на **`https://panel.domain.com/login?local=1`**. Якщо в `/etc/novus/secrets/novus-panel.env` установлено `NOVUS_SSO_ONLY=true`, змініть значення на `false` і перезапустіть `novus-panel`.

**Що означає HTTP `423 step_up_required`?**  
Дія потребує свіжої перевірки 6-значним кодом TOTP. Пройдіть перевірку в модальному вікні (`POST /api/auth/mfa/verify`) і повторіть запит.

## Термінал, сервери, вебсайти, бази даних і файли

**Чому окремий розділ `/terminal` повертає `pty_instance_required`?**  
У `0.12.1-dev` сторінка `/terminal` (`TerminalIndex.vue`) працює лише як бічна панель перегляду журналів (`buildSocketUrl()` повертає `null`). Щоб відкрити інтерактивну PTY-консоль, перейдіть до **Infrastructure → Dockers → Servers → `<server>` → Console** (`InstanceConsole.vue`).

**Чи можна відкрити SSH-оболонку на порту `2022`?**  
Ні. Слухач `novus-agent` на порту `:2022` працює **лише для SFTP** — обробники оболонки (shell) та `exec` навмисно вимкнено.

**Чому не запустилося перенесення екземпляра між вузлами?**  
Усі 8 прапорців `NOVUS_AGENT_INSTANCE_TRANSFER_*_ENABLED` у `novus-agent` та `NOVUS_INSTANCE_TRANSFER_*_ENABLED` у `novus-panel` за замовчуванням мають значення **`false`**. Спочатку явно увімкніть їх з обох боків.

**Чи потрібна MariaDB для роботи `panel-core`?**  
Ні. Дані Control-Plane зберігаються суто в **PostgreSQL 18** (`novus_os`, `novus_id`, `novus_sd`). `PAYLOAD_DB_*` (MariaDB) є необов'язковою для розміщуваних клієнтських баз даних.

**Чому два файли міграцій мають спільний префікс `0024_`?**  
Історично `0024_novus_os_vfs_upload_sessions_pg18.sql` і `0024_panel_backup_artifacts_pg18.sql` використовують один префікс. Обидві міграції ідемпотентні та коректно застосовуються скриптом `deploy/migrate-postgres.sh`.

**Чому Nginx відхилив зміну конфігурації вебсайту в `v0.8.1-dev`?**  
Новий захист від конфліктів (`conflicts.go`) блокує дубльовані `server_name`, дубльовані `default_server` і назви `limit_req_zone`, що перетинаються в `/etc/nginx/sites-enabled/` та `/etc/nginx/conf.d/`.

**Які обмеження на архіви й завантаження діють у розділі «Файли» (`/files`)?**  
Завантаження через проксі Nginx за замовчуванням: `64 MiB`. Чанкове завантаження: фрагменти по `4 MiB` до `10 GiB` (TTL 2 години). Пряме потокове завантаження на агент: оминає Nginx, якщо задано всі 4 змінні `NOVUS_AGENT_UPLOAD_*`. Розпакування/стиснення архівів: архів до `512 MiB`, `10,000` записів, один файл до `1 GiB`, сумарний розпакований обсяг до `4 GiB`.

**Чому розділи `Bots`, `Loader Studio` та `Matrices Editor` відсутні в бічному меню?**  
Це відкладені модулі v1.1, вилучені з `core-go/web/dist` (`__NOVUS_INCLUDE_V11_MODULES__ = false`) і заблоковані перевіркою `audit-go-openapi -strict`. *(Примітка: намір агента gRPC `matrix.deploy` досі працює.)*

**Чому `POST /api/v1/ai/nova/chat` повертає `503 nova_not_configured`?**  
Значення за замовчуванням за принципом fail-closed, коли `ai.nova_endpoint` і `ai.nova_api_key` не задано в розділі **Settings → Integrations**.

## Резервні копії, модулі, оновлення та безпека

**Як змінити ліміти CPU/RAM для `novus-agent`?**  
Змініть `NOVUS_AGENT_RESOURCE_PROFILE` (`tiny`, `standard`, `performance`) у `/etc/novus/novus-agent.env` (використовується drop-in файлом systemd `20-resource-profile.conf`, а не бінарним файлом Go) та виконайте `sudo systemctl daemon-reload && sudo systemctl restart novus-agent`.

**Як безпечно оновити `novus-agent`?**  
Відкрийте **Infrastructure → Nodes → Check for Updates → Update Agent** (`UpdateAgent` звіряє SHA-256 із `checksums.txt`, зберігає `/usr/local/bin/novus-agent.bak` і чисто перезапускає службу без зупинки контейнерів).

**Чому в `modules/registry/index.json` для кожного модуля вказано версію `1.0.0`?**  
Файл `registry/index.json` датовано `2026-11-07`, і його не перезбирали / не перепідписували після підвищення версій модулів (`1.1.0`, `1.1.1`, `1.2.0`). Перевірені відмінності між файлами на диску та реєстром див. у `docs/technical-spec.md` кожного модуля.

**Чому `service-desk` позначено як заглушку, якщо `/service-desk` працює в панелі?**  
Окремий плагін `modules/modules/service-desk` порожній (0 файлів UI, 0 маршрутів). Робочий маршрут панелі `/service-desk` обслуговується напряму вбудованим Go-доменом **`ims`** у `panel-core`.

**Чи ввімкнено за замовчуванням перевірку ліцензії Ed25519?**  
Ні. `NOVUS_LICENSE_ENFORCEMENT` за замовчуванням має значення `off` як у `panel-core`, так і в `agent-core`.
