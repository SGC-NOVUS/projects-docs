---
id: operator-runbook-key-rotation
cluster: novus-os
category: panel-core-panel-core-operators
order: 50
status: active
version: 0.12.1-dev
title: "Ранбук — ротация ключей, сертификатов и JWKS"
description: "Регламент безопасности по ротации master.sealed, node.kek, ключей RSA JWKS для novus-id, внутренних сертификатов ECDSA mTLS, HMAC-секретов агента и секретов OAuth2."
last_updated: '2026-12-31'
source_locale: en
locale: ru
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/operators/key-and-cert-rotation.md
managed_by: sync_private_docs
---
# Ранбук: ротация ключей, сертификатов и JWKS

- **Предварительные требования:** проверенная внешняя зашифрованная резервная копия текущего каталога `/etc/novus/` и дампов PostgreSQL.
- **Риск:** высокий — прерывание ротации на промежуточном шаге может нарушить расшифровку сохраненных секретов или привести к отклонению активных токенов.

## 1. Ротация мастер-ключа Control-Plane (`master.sealed`)

```bash
sudo -u novus env $(grep -v '^#' /etc/novus/secrets/novus-panel.env | xargs) \
  /usr/local/bin/novus-panel rotate-master-key --help
```

Следуйте флагам команды, чтобы выполнить ротацию с активного ключа в `master.sealed.next`, атомарно переключить ключ, перезапустить `novus-panel` и немедленно обновить внешнюю резервную копию.

## 2. Ротация ключа подписи OIDC для `novus-id` (`active.pem` и JWKS)

Чтобы не аннулировать активные JWT во время ротации:

1. Извлеките текущий открытый ключ из `/etc/novus/id-go/active.pem` и добавьте его в `NOVUS_ID_RETIRED_JWKS_FILE` (или `NOVUS_ID_RETIRED_PUBLIC_KEYS`) в файле `/etc/novus/secrets/novus-id.env`.
2. Сгенерируйте новый закрытый ключ RSA-2048 в формате PKCS#8 (`0600 novus_id:novus_id`), заменив `/etc/novus/id-go/active.pem`.
3. Перезапустите `novus-id`: `systemctl restart novus-id`.
4. Убедитесь, что и новый, и выведенный из эксплуатации ключи отображаются в `https://id.domain.com/.well-known/jwks.json`.
5. После истечения максимального времени жизни токенов удалите старый открытый ключ и перезапустите `novus-id`.

## 3. Ротация внутренних сертификатов mTLS (`/etc/novus/tls/`)

- Конечные сертификаты (`agent.crt`, `panel-client.crt`), выпущенные `novus-installer`, истекают через **3 года**; корневой CA (`ca.crt`) истекает через **10 лет**.
- Выпустите новые конечные сертификаты, подписанные `ca.key` (`agent.crt` с SAN `DNS:localhost, IP:127.0.0.1`; `panel-client.crt` с `ClientAuth`), задайте права `0600` для файлов `.key` и перезапустите `novus-agent` и `novus-panel`.
- Проверьте сквозную работу mTLS с помощью `novus-grpc-probe -insecure=false`.

## 4. Ротация мастер-секрета агента и KEK узла

- **Мастер-секрет HMAC:** запустите ротацию через `NovusAgent.RotateMasterSecret` (в настройках узла панели), чтобы и `novus-panel`, и `agent.yaml` обновились атомарно.
- **Секрет клиента OAuth2 (доверенный системный клиент):**
  ```bash
  sudo -u novus_id env $(grep -v '^#' /etc/novus/secrets/novus-id.env | xargs) \
    /usr/local/bin/novus-id client-rotate <client-id> https://panel.domain.com/api/auth/sso/callback
  ```
- **Пользовательский секрет клиента OAuth2:** выполните ротацию непосредственно в портале учетной записи → **OAuth Apps** (`0082`).

## 5. Проверка и откат

Подтвердите вход в панель (`panel.domain.com`), работу обнаружения SSO (`/.well-known/openid-configuration`), телеметрию узла (`online`) и код завершения `0` команды `audit-node-credentials`. Сохраняйте предыдущую резервную копию секретов в автономном хранилище до завершения проверки, после чего безопасно удалите ее в соответствии с политикой хранения.
