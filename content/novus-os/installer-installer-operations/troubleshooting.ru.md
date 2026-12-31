---
id: installer-troubleshooting
cluster: novus-os
category: installer-installer-operations
order: 110
status: active
version: 0.2.4-dev
title: "Устранение неполадок установщика"
description: "Руководство по диагностике на основе симптомов для сбоев предварительной проверки, проблем PostgreSQL/PGDG, ошибок Certbot SAN, повторных проверок готовности, сопряжения локального агента, ошибок шага 16 и анализа журналов."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/installer
source_branch: main
source_path: docs/TROUBLESHOOTING.md
managed_by: sync_private_docs
---
# Устранение неполадок установщика

Используйте это руководство для диагностики реальных сценариев сбоев, наблюдаемых в `novus-installer` (`v0.2.4-dev`).

## Диагностические журналы и команды

```bash
# Installer structured audit log (JSON lines)
sudo tail -n 100 /etc/novus/installer-audit.log

# Service health and journal logs
sudo systemctl status novus-id novus-panel novus-agent --no-pager
sudo journalctl -u novus-id -u novus-panel -u novus-agent -n 120 --no-pager

# Verify Nginx syntax and vhosts
sudo nginx -t && ls -la /etc/nginx/sites-enabled/

# Test local Panel health endpoint directly
curl -i -H "Host: panel.domain.com" http://127.0.0.1:18087/api/health
```

## Типовые сбои и способы решения

### 1. Предварительная проверка (preflight) завершается ошибкой сразу при запуске

- **Причина:** Запуск выполнен не от `root`, неподдерживаемая ОС/версия, `< 2 GiB` RAM, `< 10 GiB` свободного места на диске или TCP-порт `80`/`443` уже занят. Обратите внимание, что резервный текст баннера всегда упоминает порты `80`/`443`, даже если не прошла другая проверка — читайте строку `Error:` над ним.
- **Проверка:**
  ```bash
  id -u
  cat /etc/os-release
  free -h && df -h /
  sudo ss -tlnp | grep -E ':80\b|:443\b'
  ```
- **Решение:** Освободите конфликтующий процесс (или используйте `--dev` исключительно на тестовых хостах или при переустановке). Требование root UID `0` невозможно обойти с помощью `--dev`.

### 2. Шаг 16 завершается с ошибкой `legacy_php_bootstrap_removed`

- **Причина:** Вы выбрали режим **Restore**, ввели значения **Security Entrance** / **Integration** на шаге 7 либо выбрали **Cloudflare KMS** (`tier2_cloudflare_zero_disk_kms`). Все три варианта вызывают удалённый PHP-помощник в `v0.2.4-dev`.
- **Решение:** Повторно запустите мастер, выбрав **Fresh Install**, **Auto-generated (`tier1_hybrid_auto_unseal`)**, пустое поле Security Entrance и пустые необязательные интеграции. Интеграции и SSO настраиваются внутри `novus-panel` после входа.

### 3. Сбой Certbot / TLS на шаге 8

- **Причина:** Отсутствует DNS-запись `A` для `panel.domain.com` **или** `id.panel.domain.com`, межсетевой экран блокирует порт `80` либо у токена Cloudflare отсутствует право `Zone:DNS:Edit`.
- **Примечание:** Начиная с `v0.2.4-dev+`, Certbot запрашивает оба домена `<domain>` и `id.<domain>` в одном сертификате. В более ранних сборках `id.<domain>` опускался, что вызывало ошибки несоответствия имени хоста TLS на виртуальном хосте IdP.
- **Проверка:**
  ```bash
  dig +short panel.domain.com
  dig +short id.panel.domain.com
  sudo certbot certificates
  ```

### 4. Сбой установки или миграции PostgreSQL / PGDG

- **Локальный режим:** Проверьте, запущен ли существующий кластер (`pg_lsclusters`). Установщик определяет имеющиеся кластеры, чтобы не подтягивать конфликтующую основную версию (например, PostgreSQL 19). Проверьте вывод `/tmp/novus_pg_setup.sql` в PTY установщика.
- **Внешний режим:** Убедитесь, что роль может подключаться с этого хоста командой `psql "<dsn>" -c "SELECT version();"`, что базы `novus_os`, `novus_id` и `novus_sd` существуют, а режим SSL соответствует настройкам сервера (`CREATE DATABASE ... \gexec` использует `|| true`, поэтому ошибки создания БД проявляются позже на этапе миграций шага 10).

### 5. Цикл проверки `/api/health` на шаге 13 завершается сбоем или панель падает после перезапуска на шаге 15

- **Причина:** Шаг 13 опрашивает `http://127.0.0.1:18087/api/health` 20 раз (игнорируя коды состояния, отличные от 502/503/504). Сбои обычно означают, что `novus-panel` аварийно завершился при запуске (повреждённый `master.sealed`, отсутствующий `node.kek`, неверный DSN или ошибка миграции). Обратите внимание, что шаг 15 перезапускает `novus-panel` без повторного цикла проверки работоспособности.
- **Проверка:** Выполните `sudo journalctl -u novus-panel -n 100 --no-pager` и проверьте `sudo -u novus /usr/local/bin/novus-panel --check-production-config 127.0.0.1:18087`.

### 6. Локальный `novus-agent` находится в офлайне или секреты не запечатаны

- **Причина:** Шаг 14 оборачивает `seal-node-grpc-secrets --apply && seed-ref-options` в `|| true`, скрывая ошибки.
- **Проверка и восстановление:**
  ```bash
  sudo systemctl status novus-agent --no-pager
  sudo journalctl -u novus-agent -n 80 --no-pager
  sudo -u novus /usr/local/bin/novus-panel seal-node-grpc-secrets --apply
  sudo -u novus /usr/local/bin/novus-panel seed-ref-options
  ```

### 7. Страница мастера остаётся пустой в браузере без доступа к интернету (air-gapped)

- **Причина:** `web/dist/index.html` загружает Vue 3, `vue-i18n`, `xterm` и Google Fonts из публичных CDN.
- **Решение:** Откройте туннелированный URL (`http://127.0.0.1:8080/?token=...`) в браузере рабочей станции, имеющей доступ в интернет к `cdn.jsdelivr.net`.

### 8. Утерян `novus-credentials.txt` или забыт начальный пароль

- **Проверка:** Убедитесь, что начальный идентификатор администратора — **`NID-0000000`**.
- **Восстановление пароля через CLI `novus-id`:**
  ```bash
  sudo -u novus_id env $(grep -v '^#' /etc/novus/secrets/novus-id.env | xargs) \
    /usr/local/bin/novus-id recover-panel-password NID-0000000
  ```

### 9. `POST /api/setup` возвращает `422` для пароля или `400` для неизвестного поля

- Убедитесь, что пароль удовлетворяет всем 5 требованиям интерфейса (длина `>= 12`, заглавная буква, строчная буква, цифра, спецсимвол).
- При прямом вызове `POST /api/setup` передавайте `GitHubPAT` (а не только `github_pat`), поскольку `Validate()` проверяет `GitHubPAT` до слияния псевдонимов.
