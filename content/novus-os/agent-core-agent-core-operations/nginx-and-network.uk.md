---
id: agent-core-nginx-network
cluster: novus-os
category: agent-core-agent-core-operations
order: 100
status: active
version: 0.8.1-dev
title: Nginx, пресети, захист від конфліктів та облік мережевого трафіку
description: Як pkg/nginx керує вебсайтами хоста (24 пресети, 4 шаблони, захист від
  конфліктів для server_name/default_server/limit_req_zone), автоподовженням ACME
  та розрахунковими циклами трафіку WAN.
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/NGINX_AND_NETWORK.md
managed_by: sync_private_docs
---
# Nginx, пресети, захист від конфліктів та облік мережевого трафіку

`novus-agent` містить виділені підсистеми вебсервера та мережі хоста в пакетах `pkg/nginx`, `pkg/acme` та `internal/modules/network`.

## Менеджер Nginx (`pkg/nginx`)

- **Пресети (`pkg/nginx/presets/*.conf`):** **24** вбудовані пресети для типових конфігурацій PHP, проксі, CMS та статичних сайтів.
- **Шаблони (`pkg/nginx/templates/*.tmpl`):** **4** шаблони Go для генерації віртуальних хостів і зворотних проксі.
- **Сторінки помилок (`pkg/nginx/assets/*.html`):** **3** статичні шаблони сторінок помилок.
- **Сторожовий таймер PHP-FPM:** відстежує та керує пулами PHP-FPM, що викликаються через підписані наміри (intents) `php_fpm.*`.

### Захист від конфліктів (`pkg/nginx/conflicts.go`, доданий у `v0.8.1-dev`)

Перед записом або перезавантаженням віртуального хоста механізм захисту від конфліктів сканує активні визначення сайтів Nginx і відхиляє колізії за такими пунктами:

1. Дубльовані записи **`server_name`**, що використовують ту саму адресу та порт прослуховування.
2. Дубльовані директиви **`default_server`** на тому самому сокеті.
3. Конфліктні визначення **`limit_req_zone`** з однаковою назвою зони.

Якщо операція збереження або застосування повертає помилку конфлікту, перевірте наявні файли в `/etc/nginx/sites-enabled/` та `/etc/nginx/conf.d/` на дублювання директиви, видаліть або перейменуйте конфліктне визначення сайту й повторно застосуйте конфігурацію через `novus-panel`.

## Автоматичний TLS / ACME (`pkg/acme`)

- Виконує цикл автоматичного подовження кожні **12 годин**.
- Підтримує перевірки Cloudflare DNS-01 через змінну `NOVUS_CLOUDFLARE_API_TOKEN` (резервні: `CLOUDFLARE_API_TOKEN`, `CF_API_TOKEN`).
- Зберігає метадані, що зчитуються методами `WebsiteSslCertificates` / `WebsiteSslCertificate` та намірами `ssl.*`, у каталозі `NOVUS_AGENT_SSL_CERT_DIR` (типово `/etc/novus/certs`).

## Збирач трафіку WAN і розрахункові цикли (`internal/modules/network`)

- Компоненти **`traffic_collector`**, **`wan_detector`** та **`wan_history`** опитують мережеві інтерфейси хоста та зберігають дельти споживання за цикл.
- Доступні через підписаний gRPC за допомогою методів `GetNetworkUsageReport`, `InitializeNetworkCycle`, `ReconfigureNetworkCycle` та `GetWanTrafficDeltas`.
- Використовуйте `novus-grpc-probe -mode network-usage` або `-mode wan-deltas` для перевірки поточних лічильників із командного рядка.
