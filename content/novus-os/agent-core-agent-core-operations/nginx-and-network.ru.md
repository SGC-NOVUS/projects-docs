---
id: agent-core-nginx-network
cluster: novus-os
category: agent-core-agent-core-operations
order: 100
status: active
version: 0.8.1-dev
title: Nginx, пресеты, защита от конфликтов и учёт сетевого трафика
description: Как pkg/nginx управляет веб-сайтами хоста (24 пресета, 4 шаблона, защита
  от конфликтов для server_name/default_server/limit_req_zone), автопродлением ACME
  и расчётными циклами трафика WAN.
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/agent-core
source_branch: GO
source_path: docs/NGINX_AND_NETWORK.md
managed_by: sync_private_docs
---
# Nginx, пресеты, защита от конфликтов и учёт сетевого трафика

`novus-agent` включает выделенные подсистемы веб-сервера и сети хоста в пакетах `pkg/nginx`, `pkg/acme` и `internal/modules/network`.

## Менеджер Nginx (`pkg/nginx`)

- **Пресеты (`pkg/nginx/presets/*.conf`):** **24** встроенных пресета для типовых конфигураций PHP, прокси, CMS и статических сайтов.
- **Шаблоны (`pkg/nginx/templates/*.tmpl`):** **4** шаблона Go для генерации виртуальных хостов и обратных прокси.
- **Страницы ошибок (`pkg/nginx/assets/*.html`):** **3** статических шаблона страниц ошибок.
- **Сторожевой таймер PHP-FPM:** отслеживает и управляет пулами PHP-FPM, вызываемыми через подписанные намерения (intents) `php_fpm.*`.

### Защита от конфликтов (`pkg/nginx/conflicts.go`, добавлена в `v0.8.1-dev`)

Перед записью или перезагрузкой виртуального хоста механизм защиты от конфликтов сканирует активные описания сайтов Nginx и отклоняет коллизии по следующим пунктам:

1. Дублирующиеся записи **`server_name`**, использующие один и тот же адрес и порт прослушивания.
2. Дублирующиеся директивы **`default_server`** на одном и том же сокете.
3. Конфликтующие определения **`limit_req_zone`** с одинаковым именем зоны.

Если операция сохранения или применения возвращает ошибку конфликта, проверьте существующие файлы в `/etc/nginx/sites-enabled/` и `/etc/nginx/conf.d/` на наличие дублирующейся директивы, удалите или переименуйте конфликтующее определение сайта и повторно примените конфигурацию через `novus-panel`.

## Автоматический TLS / ACME (`pkg/acme`)

- Выполняет цикл автоматического продления каждые **12 часов**.
- Поддерживает проверки Cloudflare DNS-01 через переменную `NOVUS_CLOUDFLARE_API_TOKEN` (резервные: `CLOUDFLARE_API_TOKEN`, `CF_API_TOKEN`).
- Хранит метаданные, считываемые методами `WebsiteSslCertificates` / `WebsiteSslCertificate` и намерениями `ssl.*`, в каталоге `NOVUS_AGENT_SSL_CERT_DIR` (по умолчанию `/etc/novus/certs`).

## Сборщик трафика WAN и расчётные циклы (`internal/modules/network`)

- Компоненты **`traffic_collector`**, **`wan_detector`** и **`wan_history`** опрашивают сетевые интерфейсы хоста и сохраняют дельты потребления за цикл.
- Доступны через подписанный gRPC с помощью методов `GetNetworkUsageReport`, `InitializeNetworkCycle`, `ReconfigureNetworkCycle` и `GetWanTrafficDeltas`.
- Используйте `novus-grpc-probe -mode network-usage` или `-mode wan-deltas` для проверки текущих счётчиков из командной строки.
