---
id: operator-runbook-key-rotation
cluster: novus-os
category: panel-core-panel-core-operators
order: 50
status: active
version: 0.12.1-dev
title: "Ранбук — ротація ключів, сертифікатів та JWKS"
description: "Регламент безпеки щодо ротації master.sealed, node.kek, ключів RSA JWKS для novus-id, внутрішніх сертифікатів ECDSA mTLS, HMAC-секретів агента та секретів OAuth2."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/operators/key-and-cert-rotation.md
managed_by: sync_private_docs
---
# Ранбук: ротація ключів, сертифікатів та JWKS

- **Передумови:** перевірена зовнішня зашифрована резервна копія поточного каталогу `/etc/novus/` і дампів PostgreSQL.
- **Ризик:** високий — переривання ротації на проміжному кроці може порушити розшифрування збережених секретів або призвести до відхилення активних токенів.

## 1. Ротація майстер-ключа Control-Plane (`master.sealed`)

```bash
sudo -u novus env $(grep -v '^#' /etc/novus/secrets/novus-panel.env | xargs) \
  /usr/local/bin/novus-panel rotate-master-key --help
```

Дотримуйтеся прапорців команди, щоб виконати ротацію з активного ключа в `master.sealed.next`, атомарно перемкнути ключ, перезапустити `novus-panel` і негайно оновити зовнішню резервну копію.

## 2. Ротація ключа підпису OIDC для `novus-id` (`active.pem` та JWKS)

Щоб не анулювати активні JWT під час ротації:

1. Витягніть поточний відкритий ключ із `/etc/novus/id-go/active.pem` і додайте його до `NOVUS_ID_RETIRED_JWKS_FILE` (або `NOVUS_ID_RETIRED_PUBLIC_KEYS`) у файлі `/etc/novus/secrets/novus-id.env`.
2. Згенеруйте новий закритий ключ RSA-2048 у форматі PKCS#8 (`0600 novus_id:novus_id`), замінивши `/etc/novus/id-go/active.pem`.
3. Перезапустіть `novus-id`: `systemctl restart novus-id`.
4. Переконайтеся, що і новий, і виведений з експлуатації ключі відображаються в `https://id.domain.com/.well-known/jwks.json`.
5. Після завершення максимального часу життя токенів видаліть старий відкритий ключ і перезапустіть `novus-id`.

## 3. Ротація внутрішніх сертифікатів mTLS (`/etc/novus/tls/`)

- Кінцеві сертифікати (`agent.crt`, `panel-client.crt`), випущені `novus-installer`, закінчуються через **3 роки**; кореневий CA (`ca.crt`) закінчується через **10 років**.
- Випустіть нові кінцеві сертифікати, підписані `ca.key` (`agent.crt` із SAN `DNS:localhost, IP:127.0.0.1`; `panel-client.crt` із `ClientAuth`), встановіть права `0600` для файлів `.key` і перезапустіть `novus-agent` та `novus-panel`.
- Перевірте наскрізну роботу mTLS за допомогою `novus-grpc-probe -insecure=false`.

## 4. Ротація майстер-секрета агента та KEK вузла

- **Майстер-секрет HMAC:** запустіть ротацію через `NovusAgent.RotateMasterSecret` (у налаштуваннях вузла панелі), щоб і `novus-panel`, і `agent.yaml` оновилися атомарно.
- **Секрет клієнта OAuth2 (довірений системний клієнт):**
  ```bash
  sudo -u novus_id env $(grep -v '^#' /etc/novus/secrets/novus-id.env | xargs) \
    /usr/local/bin/novus-id client-rotate <client-id> https://panel.domain.com/api/auth/sso/callback
  ```
- **Користувацький секрет клієнта OAuth2:** виконайте ротацію безпосередньо на порталі облікового запису → **OAuth Apps** (`0082`).

## 5. Перевірка та відкат

Підтвердьте вхід до панелі (`panel.domain.com`), роботу виявлення SSO (`/.well-known/openid-configuration`), телеметрію вузла (`online`) та код завершення `0` команди `audit-node-credentials`. Зберігайте попередню резервну копію секретів в автономному сховищі до завершення перевірки, після чого безпечно видаліть її відповідно до політики зберігання.
