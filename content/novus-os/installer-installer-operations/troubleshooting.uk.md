---
id: installer-troubleshooting
cluster: novus-os
category: installer-installer-operations
order: 110
status: active
version: 0.2.4-dev
title: "Усунення несправностей інсталятора"
description: "Посібник із діагностики за симптомами для збоїв попередньої перевірки, проблем PostgreSQL/PGDG, помилок Certbot SAN, повторних перевірок готовності, сполучення локального агента, помилок кроку 16 та аналізу журналів."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/installer
source_branch: main
source_path: docs/TROUBLESHOOTING.md
managed_by: sync_private_docs
---
# Усунення несправностей інсталятора

Використовуйте цей посібник для діагностики реальних сценаріїв збоїв, що спостерігаються в `novus-installer` (`v0.2.4-dev`).

## Діагностичні журнали та команди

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

## Типові збої та способи вирішення

### 1. Попередня перевірка (preflight) завершується помилкою відразу під час запуску

- **Причина:** Запуск виконано не від `root`, непідтримувана ОС/версія, `< 2 GiB` RAM, `< 10 GiB` вільного місця на диску або TCP-порт `80`/`443` уже зайнятий. Зверніть увагу, що резервний текст банера завжди згадує порти `80`/`443`, навіть якщо не пройшла інша перевірка — читайте рядок `Error:` над ним.
- **Перевірка:**
  ```bash
  id -u
  cat /etc/os-release
  free -h && df -h /
  sudo ss -tlnp | grep -E ':80\b|:443\b'
  ```
- **Рішення:** Звільніть конфліктний процес (або використовуйте `--dev` виключно на тестових хостах чи під час перевстановлення). Вимогу root UID `0` неможливо обійти за допомогою `--dev`.

### 2. Крок 16 завершується з помилкою `legacy_php_bootstrap_removed`

- **Причина:** Ви обрали режим **Restore**, ввели значення **Security Entrance** / **Integration** на кроці 7 або обрали **Cloudflare KMS** (`tier2_cloudflare_zero_disk_kms`). Усі три варіанти викликають видалений PHP-помічник у `v0.2.4-dev`.
- **Рішення:** Повторно запустіть майстер, обравши **Fresh Install**, **Auto-generated (`tier1_hybrid_auto_unseal`)**, порожнє поле Security Entrance і порожні необов'язкові інтеграції. Інтеграції та SSO налаштовуються всередині `novus-panel` після входу.

### 3. Збій Certbot / TLS на кроці 8

- **Причина:** Відсутній DNS-запис `A` для `panel.domain.com` **або** `id.panel.domain.com`, міжмережевий екран блокує порт `80` або токен Cloudflare не має права `Zone:DNS:Edit`.
- **Примітка:** Починаючи з `v0.2.4-dev+`, Certbot запитує обидва домени `<domain>` та `id.<domain>` в одному сертифікаті. У попередніх збірках `id.<domain>` пропускався, що спричиняло помилки невідповідності імені хоста TLS на віртуальному хості IdP.
- **Перевірка:**
  ```bash
  dig +short panel.domain.com
  dig +short id.panel.domain.com
  sudo certbot certificates
  ```

### 4. Збій встановлення або міграції PostgreSQL / PGDG

- **Локальний режим:** Перевірте, чи запущено наявний кластер (`pg_lsclusters`). Інсталятор виявляє наявні кластери, щоб не підтягувати конфліктну основну версію (наприклад, PostgreSQL 19). Перевірте вивід `/tmp/novus_pg_setup.sql` у PTY інсталятора.
- **Зовнішній режим:** Переконайтеся, що роль може підключатися з цього хоста командою `psql "<dsn>" -c "SELECT version();"`, що бази `novus_os`, `novus_id` та `novus_sd` існують, а режим SSL відповідає налаштуванням сервера (`CREATE DATABASE ... \gexec` використовує `|| true`, тому помилки створення БД проявляються пізніше на етапі міграцій кроку 10).

### 5. Цикл перевірки `/api/health` на кроці 13 завершується збоєм або панель падає після перезапуску на кроці 15

- **Причина:** Крок 13 опитує `http://127.0.0.1:18087/api/health` 20 разів (ігноруючи коди стану, відмінні від 502/503/504). Збої зазвичай означають, що `novus-panel` аварійно завершився під час запуску (пошкоджений `master.sealed`, відсутній `node.kek`, хибний DSN або помилка міграції). Зверніть увагу, що крок 15 перезапускає `novus-panel` без повторного циклу перевірки працездатності.
- **Перевірка:** Виконайте `sudo journalctl -u novus-panel -n 100 --no-pager` і перевірте `sudo -u novus /usr/local/bin/novus-panel --check-production-config 127.0.0.1:18087`.

### 6. Локальний `novus-agent` перебуває в офлайні або секрети не запечатані

- **Причина:** Крок 14 обгортає `seal-node-grpc-secrets --apply && seed-ref-options` у `|| true`, приховуючи помилки.
- **Перевірка та відновлення:**
  ```bash
  sudo systemctl status novus-agent --no-pager
  sudo journalctl -u novus-agent -n 80 --no-pager
  sudo -u novus /usr/local/bin/novus-panel seal-node-grpc-secrets --apply
  sudo -u novus /usr/local/bin/novus-panel seed-ref-options
  ```

### 7. Сторінка майстра залишається порожньою в браузері без доступу до інтернету (air-gapped)

- **Причина:** `web/dist/index.html` завантажує Vue 3, `vue-i18n`, `xterm` і Google Fonts із публічних CDN.
- **Рішення:** Відкрийте тунельований URL (`http://127.0.0.1:8080/?token=...`) у браузері робочої станції, яка має доступ до інтернету до `cdn.jsdelivr.net`.

### 8. Втрачено `novus-credentials.txt` або забуто початковий пароль

- **Перевірка:** Переконайтеся, що початковий ідентифікатор адміністратора — **`NID-0000000`**.
- **Відновлення пароля через CLI `novus-id`:**
  ```bash
  sudo -u novus_id env $(grep -v '^#' /etc/novus/secrets/novus-id.env | xargs) \
    /usr/local/bin/novus-id recover-panel-password NID-0000000
  ```

### 9. `POST /api/setup` повертає `422` для пароля або `400` для невідомого поля

- Переконайтеся, що пароль відповідає всім 5 вимогам інтерфейсу (довжина `>= 12`, велика літера, мала літера, цифра, спецсимвол).
- Під час прямого виклику `POST /api/setup` передавайте `GitHubPAT` (а не лише `github_pat`), оскільки `Validate()` перевіряє `GitHubPAT` до злиття псевдонімів.
