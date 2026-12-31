---
id: user-end-to-end-journeys
cluster: novus-os
category: panel-core-panel-core-manual
order: 80
status: active
version: 0.12.1-dev
title: Наскрізні сценарії користувача
description: Чотири повні перевірені покрокові інструкції — від чистого VPS до HTTPS-сайту,
  Docker- або ігрового сервера з Restore Drill, багатовузлового корпоративного SSO
  та реагування на інциденти з ротацією ключів.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/user/end-to-end-journeys.md
managed_by: sync_private_docs
---
# Наскрізні сценарії користувача

Пройдіть ці повні сценарії від початку до кінця, щоб побачити, як `installer`, `panel-core`, `novus-id`, `agent-core` і `modules` працюють разом у реальних процесах.

---

## Сценарій A — Від чистого VPS до промислового HTTPS-сайту

1. **Підготуйте DNS:** створіть записи `A` для `panel.domain.com`, `id.domain.com` та `site.domain.com`, що вказують на IP-адресу вашого VPS.
2. **Запустіть `novus-installer` (`v0.2.4-dev`):**
   - Завантажте бінарний файл і перевірте `checksums.txt`.
   - Запустіть через SSH-тунель: `sudo ./novus-installer --listen 127.0.0.1:8080`.
   - Пройдіть 7 кроків майстра, обравши **Fresh Install**, **Let's Encrypt** *(пам’ятайте, що у `v0.2.4-dev` SAN включає `id.<domain>`)*, **Local PostgreSQL**, **`tier1_hybrid_auto_unseal`** та **порожні необов’язкові інтеграції** *(Step 16 Restore / Integrations / Cloudflare KMS повертають `legacy_php_bootstrap_removed`)*.
   - Натисніть **Download TXT** (доступно під час налаштування та на екрані **Success**), щоб зберегти **`novus-credentials.txt`** до того, як інсталятор видалить сам себе.
3. **Захистіть `NID-0000000` (`global_admin`):**
   - Увійдіть за адресою `https://panel.domain.com/login` під обліковим записом `NID-0000000` із паролем початкового налаштування.
   - Відкрийте **Профіль → Безпека** (`GoPasskeys.vue` / TOTP): підключіть TOTP, збережіть **10 кодів відновлення (`XXXX-XXXX`)** в автономному сховищі та зареєструйте щонайменше **два ключі WebAuthn Passkeys**.
4. **Перевірте стан локального вузла:** відкрийте **Інфраструктура → Вузли** та переконайтеся, що `127.0.0.1:9443` відображає статус **`online`**.
5. **Створіть вебсайт:**
   - Відкрийте **Інфраструктура → Вебсайти → Додати вебсайт** (`websites-create-site`).
   - Вкажіть `site.domain.com`, виберіть ціль PHP/статичний сайт/проксі/контейнер та один із **24 пресетів Nginx**.
   - Відкрийте вкладку **SSL** і випустіть сертифікат **Let's Encrypt HTTP-01** (переконайтеся, що порт `80/tcp` відкритий) або **Cloudflare DNS-01**. Вкажіть `renewDaysBefore` (`14..30`).
   - Збережіть зміни. **Захист від конфліктів** у `agent-core` `v0.8.1-dev` перевіряє відсутність дублювання `server_name`, `default_server` і `limit_req_zone`.
6. **Завантажте вміст:** відкрийте **Ресурси → Файли**, перейдіть у `/var/lib/novus/volumes/web/...` і завантажте/розпакуйте файли (дотримуючись лімітів `512 MiB` / `10,000` записів, фрагментованого завантаження по `4 MiB` до `10 GiB` або SFTP `:2022`).
7. **Налаштуйте моніторинг доступності:** відкрийте **Огляд → Моніторинг → Додати ціль** (`monitoring-new-target`), створіть пробу **`http`** для `https://site.domain.com` (`interval_sec: 60`, `timeout_ms: 5000`, `expect_status: 200`) і натисніть **Probe Now**.

---

## Сценарій B — Ігровий / Docker-сервер із резервним копіюванням та автоматизованим Restore Drill

1. **Створіть екземпляр:** відкрийте **Інфраструктура → Dockers → Сервери → Створити екземпляр** (`ServerCreateWizard.vue`, 4 кроки). Виберіть вузол, матрицю/образ, `cpu_pct` (`10..800`), `ram_mb` (`64..65536`), `disk_mb` (`0..102400`), `swap_mb` (`0..32768`) і порт (`1..65535`).
2. **Додайте ігрові налаштування:** на сторінці `/dockers/servers/:id` → **Параметри** введіть токен Steam GSLT та ідентифікатори колекцій Workshop.
3. **Запустіть і підключіться до живої консолі:** на вкладці **Огляд** натисніть **Start**. Перейдіть на вкладку **Консоль (`InstanceConsole.vue`)** — вона випускає квиток через `POST /api/instances/{nid}/pty-ticket` і відкриває `GET /ws/instances/{nid}/pty?ticket=...`. *(Не використовуйте окрему сторінку `/terminal` для живої сесії PTY.)*
4. **Автоматизуйте перезапуски:** на вкладці **Розклад** створіть завдання перезапуску в позапікові години, яке виконує `instance_schedule_worker`.
5. **Безпечно делегуйте доступ:** створіть обліковий запис у **Система → Користувачі** з роллю `server_admin` (або надайте доступ до окремого екземпляра на вкладці **Доступ** `/api/instances/subusers/grant`), щоб оператор керував лише цим сервером.
6. **Налаштуйте резервне копіювання Zero-Knowledge і Restore Drill:**
   - Відкрийте **Ресурси → Резервні копії → Сховища**, запустіть `backups-storage-wizard` (за потреби увімкніть Rclone Crypt AES-256-GCM і збережіть ключ відновлення офлайн через `backups-recovery-key-modal`).
   - У розділі **Плани** (`backups-plan-modal`) задайте розклад щоденних резервних копій (`retention_days` `1..3650`).
   - Виконайте первинне резервне копіювання та натисніть **Lock**, щоб зафіксувати його як еталонну копію.
   - Відкрийте **`GoRestoreDrill.vue`** (`<details data-panel-operations>`), введіть `artifact_id`, новий UUID `operation_id` та 6-значний код TOTP (`backup_copy_totp`), після чого переконайтеся, що перевірка Restore Drill завершилася успішно.

---

## Сценарій C — Багатовузловий кластер і корпоративний зовнішній OIDC SSO

1. **Підготуйте вузол 2:** встановіть `novus-agent` (`v0.8.1-dev`) через `dist/install-novus-agent.sh` (із перевіркою SHA-256), увімкніть mTLS (`NOVUS_AGENT_GRPC_CLIENT_CA`), переконайтеся, що активні `Type=notify` / `WatchdogSec=30`, і перевірте синхронізацію NTP (`±15s`).
2. **Виконайте сполучення вузла 2:** запустіть `sudo novus-agent generate-pairing-token --ttl-minutes 15`, потім додайте `node2.domain.com:9443` у **Інфраструктура → Вузли**.
3. **Перевірте шлях оновлень:** натисніть **Check for Updates** на вузлі 2, щоб підтвердити доступність релізів GitHub (`SGC-NOVUS/agent`).
4. **Налаштуйте зовнішній OIDC (`sso_external`, гаряче перезавантаження):**
   - Відкрийте **Адміністрування → Налаштування → SSO** (`SsoSettingsView.vue`).
   - Введіть Issuer URL (`https://sso.domain.com`), Client ID і Client Secret; підтвердіть redirect URI `https://panel.domain.com/api/auth/sso/callback`.
   - Натисніть **Probe** (`/api/novusid/admin/external/probe`) для перевірки метаданих discovery.
5. **Протестуйте перед примусовим увімкненням:** відкрийте вікно інкогніто та пройдіть вхід через SSO від початку до кінця.
6. **Увімкніть примусовий режим і задокументуйте аварійний доступ:** перемкніть **`enforce_panel_login`** (`a8d7e8e`). Переконайтеся, що неаутентифіковані запити перенаправляються на SSO, і занотуйте резервний URL аварійного входу **`https://panel.domain.com/login?local=1`** у своєму операційному посібнику.
7. **Додатково — випуск OAuth2-застосунків розробників:** розробники можуть увійти на `https://id.domain.com/account` → **OAuth Apps** і самостійно зареєструвати до **10** застосунків (`nid_app_...` / `nsec_...`, PKCE `S256`, перенаправлення лише через HTTPS, `is_trusted=false`).

---

## Сценарій D — Реагування на інциденти, відновлення та ротація секретів

1. **Виявлення та первинна діагностика:** перегляньте активні сповіщення в **Огляд → Моніторинг** та **IMS (`/service-desk`)**. Виконайте:
   ```bash
   sudo systemctl status novus-panel novus-id novus-agent nginx postgresql --no-pager
   sudo journalctl -u novus-panel -u novus-id -u novus-agent -n 120 --no-pager
   ```
   Використовуйте `novus-grpc-probe`, якщо вузол повертає `agent_contract_unavailable`.
2. **Знайдіть точний код помилки:** зіставте повернутий код помилки JSON із [Реєстром кодів помилок і усунення несправностей](../TROUBLESHOOTING.md) (наприклад, `423 step_up_required`, `sso_unavailable`, `database_restore_transfer_failed`, `oauth_app_limit_reached`, `503 nova_not_configured`, `reconciling`).
3. **Відновіть уражене навантаження або дані:** виконайте відновлення з останнього знімка, підтвердженого Restore Drill, або проведіть повне відновлення PostgreSQL із файлів `.dump` за [Посібником із баз даних та аварійного відновлення](../operators/databases-and-dr.md).
4. **Виконайте ротацію скомпрометованих облікових даних:** дотримуючись [Ротації ключів, сертифікатів і JWKS](../operators/key-and-cert-rotation.md), замініть скомпрометовані API-ключі, секрети клієнтів OAuth2 (`client-rotate` або портал облікового запису), HMAC-секрет агента (`RotateMasterSecret`), ключ підпису RSA `novus-id` (`active.pem` + `NOVUS_ID_RETIRED_JWKS_FILE`) або `master.sealed` (`novus-panel rotate-master-key`).
5. **Перевірка після інциденту:** відкличте сесії скомпрометованих облікових записів, переконайтеся, що `novus-panel audit-node-credentials` завершується з кодом `0`, перевірте `https://panel.domain.com/login?local=1` і discovery SSO та зафіксуйте першопричину в **IMS (`/service-desk`)**.
