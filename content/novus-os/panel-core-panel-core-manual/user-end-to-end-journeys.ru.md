---
id: user-end-to-end-journeys
cluster: novus-os
category: panel-core-panel-core-manual
order: 80
status: active
version: 0.12.1-dev
title: Сквозные пользовательские сценарии
description: Четыре полных проверенных пошаговых руководства — от чистого VPS до HTTPS-сайта,
  Docker- или игрового сервера с Restore Drill, многоузлового корпоративного SSO
  и реагирования на инциденты с ротацией ключей.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/user/end-to-end-journeys.md
managed_by: sync_private_docs
---
# Сквозные пользовательские сценарии

Пройдите эти полные сценарии от начала до конца, чтобы увидеть, как `installer`, `panel-core`, `novus-id`, `agent-core` и `modules` работают вместе в реальных задачах.

---

## Сценарий A — От чистого VPS до промышленного HTTPS-сайта

1. **Подготовьте DNS:** создайте записи `A` для `panel.domain.com`, `id.domain.com` и `site.domain.com`, указывающие на IP-адрес вашего VPS.
2. **Запустите `novus-installer` (`v0.2.4-dev`):**
   - Скачайте бинарный файл и проверьте `checksums.txt`.
   - Запустите через SSH-туннель: `sudo ./novus-installer --listen 127.0.0.1:8080`.
   - Пройдите 7 шагов мастера, выбрав **Fresh Install**, **Let's Encrypt** *(учтите, что в `v0.2.4-dev` SAN включает `id.<domain>`)*, **Local PostgreSQL**, **`tier1_hybrid_auto_unseal`** и **пустые необязательные интеграции** *(Step 16 Restore / Integrations / Cloudflare KMS возвращают `legacy_php_bootstrap_removed`)*.
   - Нажмите **Download TXT** (доступно во время настройки и на экране **Success**), чтобы сохранить **`novus-credentials.txt`** до того, как установщик удалит сам себя.
3. **Защитите `NID-0000000` (`global_admin`):**
   - Войдите по адресу `https://panel.domain.com/login` под учётной записью `NID-0000000` с паролем начальной настройки.
   - Откройте **Профиль → Безопасность** (`GoPasskeys.vue` / TOTP): подключите TOTP, сохраните **10 кодов восстановления (`XXXX-XXXX`)** в автономном хранилище и зарегистрируйте не менее **двух ключей WebAuthn Passkeys**.
4. **Проверьте состояние локального узла:** откройте **Инфраструктура → Узлы** и убедитесь, что `127.0.0.1:9443` отображает статус **`online`**.
5. **Создайте веб-сайт:**
   - Откройте **Инфраструктура → Веб-сайты → Добавить веб-сайт** (`websites-create-site`).
   - Укажите `site.domain.com`, выберите цель PHP/статический сайт/прокси/контейнер и один из **24 пресетов Nginx**.
   - Откройте вкладку **SSL** и выпустите сертификат **Let's Encrypt HTTP-01** (убедитесь, что порт `80/tcp` открыт) или **Cloudflare DNS-01**. Задайте `renewDaysBefore` (`14..30`).
   - Сохраните изменения. **Защита от конфликтов** в `agent-core` `v0.8.1-dev` проверяет отсутствие дублирующихся `server_name`, `default_server` и `limit_req_zone`.
6. **Загрузите контент:** откройте **Ресурсы → Файлы**, перейдите в `/var/lib/novus/volumes/web/...` и загрузите/распакуйте файлы (соблюдая лимиты `512 MiB` / `10,000` записей, фрагментированную загрузку по `4 MiB` до `10 GiB` или SFTP `:2022`).
7. **Настройте мониторинг доступности:** откройте **Обзор → Мониторинг → Добавить цель** (`monitoring-new-target`), создайте пробу **`http`** для `https://site.domain.com` (`interval_sec: 60`, `timeout_ms: 5000`, `expect_status: 200`) и нажмите **Probe Now**.

---

## Сценарий B — Игровой / Docker-сервер с резервным копированием и автоматизированным Restore Drill

1. **Создайте экземпляр:** откройте **Инфраструктура → Dockers → Серверы → Создать экземпляр** (`ServerCreateWizard.vue`, 4 шага). Выберите узел, матрицу/образ, `cpu_pct` (`10..800`), `ram_mb` (`64..65536`), `disk_mb` (`0..102400`), `swap_mb` (`0..32768`) и порт (`1..65535`).
2. **Добавьте игровые параметры:** на странице `/dockers/servers/:id` → **Параметры** укажите токен Steam GSLT и идентификаторы коллекций Workshop.
3. **Запустите и подключитесь к живой консоли:** на вкладке **Обзор** нажмите **Start**. Перейдите на вкладку **Консоль (`InstanceConsole.vue`)** — она выпускает билет через `POST /api/instances/{nid}/pty-ticket` и открывает `GET /ws/instances/{nid}/pty?ticket=...`. *(Не используйте отдельную страницу `/terminal` для живой сессии PTY.)*
4. **Автоматизируйте перезапуски:** на вкладке **Расписание** создайте задачу перезапуска во внепиковое время, выполняемую `instance_schedule_worker`.
5. **Безопасно делегируйте доступ:** создайте учётную запись в **Система → Пользователи** с ролью `server_admin` (или предоставьте доступ к конкретному экземпляру на вкладке **Доступ** `/api/instances/subusers/grant`), чтобы оператор управлял только этим сервером.
6. **Настройте резервное копирование Zero-Knowledge и Restore Drill:**
   - Откройте **Ресурсы → Резервные копии → Хранилища**, запустите `backups-storage-wizard` (при необходимости включите Rclone Crypt AES-256-GCM и сохраните ключ восстановления офлайн через `backups-recovery-key-modal`).
   - В разделе **Планы** (`backups-plan-modal`) задайте расписание ежедневных резервных копий (`retention_days` `1..3650`).
   - Выполните первичное резервное копирование и нажмите **Lock**, чтобы зафиксировать его как эталонную копию.
   - Откройте **`GoRestoreDrill.vue`** (`<details data-panel-operations>`), введите `artifact_id`, новый UUID `operation_id` и 6-значный код TOTP (`backup_copy_totp`), после чего убедитесь, что проверка Restore Drill завершилась успешно.

---

## Сценарий C — Многоузловой кластер и корпоративный внешний OIDC SSO

1. **Подготовьте узел 2:** установите `novus-agent` (`v0.8.1-dev`) с помощью `dist/install-novus-agent.sh` (с проверкой SHA-256), включите mTLS (`NOVUS_AGENT_GRPC_CLIENT_CA`), убедитесь, что активны `Type=notify` / `WatchdogSec=30`, и проверьте синхронизацию NTP (`±15s`).
2. **Выполните сопряжение узла 2:** запустите `sudo novus-agent generate-pairing-token --ttl-minutes 15`, затем добавьте `node2.domain.com:9443` в **Инфраструктура → Узлы**.
3. **Проверьте путь обновлений:** нажмите **Check for Updates** на узле 2, чтобы убедиться в доступности релизов GitHub (`SGC-NOVUS/agent`).
4. **Настройте внешний OIDC (`sso_external`, горячая перезагрузка):**
   - Откройте **Администрирование → Настройки → SSO** (`SsoSettingsView.vue`).
   - Введите Issuer URL (`https://sso.domain.com`), Client ID и Client Secret; подтвердите redirect URI `https://panel.domain.com/api/auth/sso/callback`.
   - Нажмите **Probe** (`/api/novusid/admin/external/probe`) для проверки метаданных discovery.
5. **Протестируйте до принудительного включения:** откройте окно инкогнито и пройдите вход через SSO от начала до конца.
6. **Включите принудительный режим и задокументируйте аварийный доступ:** переключите **`enforce_panel_login`** (`a8d7e8e`). Убедитесь, что неаутентифицированные запросы перенаправляются на SSO, и зафиксируйте резервный URL аварийного входа **`https://panel.domain.com/login?local=1`** в эксплуатационном регламенте.
7. **Дополнительно — выпуск OAuth2-приложений разработчиков:** разработчики могут войти на `https://id.domain.com/account` → **OAuth Apps** и самостоятельно зарегистрировать до **10** приложений (`nid_app_...` / `nsec_...`, PKCE `S256`, перенаправления только по HTTPS, `is_trusted=false`).

---

## Сценарий D — Реагирование на инциденты, восстановление и ротация секретов

1. **Обнаружение и первичная диагностика:** просмотрите активные оповещения в **Обзор → Мониторинг** и **IMS (`/service-desk`)**. Выполните:
   ```bash
   sudo systemctl status novus-panel novus-id novus-agent nginx postgresql --no-pager
   sudo journalctl -u novus-panel -u novus-id -u novus-agent -n 120 --no-pager
   ```
   Используйте `novus-grpc-probe`, если узел возвращает `agent_contract_unavailable`.
2. **Найдите точный код ошибки:** сопоставьте возвращённый код ошибки JSON с [Реестром кодов ошибок и устранения неполадок](../TROUBLESHOOTING.md) (например, `423 step_up_required`, `sso_unavailable`, `database_restore_transfer_failed`, `oauth_app_limit_reached`, `503 nova_not_configured`, `reconciling`).
3. **Восстановите затронутую нагрузку или данные:** выполните восстановление из последнего снимка, подтверждённого Restore Drill, либо проведите полное восстановление PostgreSQL из файлов `.dump` по [Регламенту баз данных и аварийного восстановления](../operators/databases-and-dr.md).
4. **Выполните ротацию скомпрометированных учётных данных:** следуя [Ротации ключей, сертификатов и JWKS](../operators/key-and-cert-rotation.md), замените скомпрометированные API-ключи, секреты клиентов OAuth2 (`client-rotate` или портал учётной записи), HMAC-секрет агента (`RotateMasterSecret`), ключ подписи RSA `novus-id` (`active.pem` + `NOVUS_ID_RETIRED_JWKS_FILE`) или `master.sealed` (`novus-panel rotate-master-key`).
5. **Проверка после инцидента:** отзовите сессии скомпрометированных учётных записей, убедитесь, что `novus-panel audit-node-credentials` завершается с кодом `0`, проверьте `https://panel.domain.com/login?local=1` и discovery SSO, а также зафиксируйте первопричину в **IMS (`/service-desk`)**.
