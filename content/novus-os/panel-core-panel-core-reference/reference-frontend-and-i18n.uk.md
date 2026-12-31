---
id: panel-core-frontend-i18n
cluster: novus-os
category: panel-core-panel-core-reference
order: 50
status: active
version: 0.12.1-dev
title: "Фронтенд-стек, теми та локалізація"
description: "Архітектура фронтенду на базі Vue 3.5 / Vite 8 / Tailwind CSS 4.3, навігація AppShell, розбіжність токенів тем, структура i18n (5 249 ключів), компіляція шаблонів листів та відкладені модулі."
last_updated: '2026-12-31'
source_locale: en
locale: uk
translation_status: translated
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/reference/frontend-and-i18n.md
managed_by: sync_private_docs
---
# Фронтенд-стек, теми та локалізація

## Стек збірки (`package.json`)

Node.js (`>=26.1.0 <27`) потрібен **лише на етапі збірки**; скомпільовані ресурси вбудовуються всередину `novus-panel` (`core-go/web/dist`) та `novus-id` (`core-go/internal/domains/novusid/web/dist`).

- **Ядро:** Vue `^3.5.47`, Vite `^8.4.1`, Tailwind CSS `^4.3.5` (`@tailwindcss/vite`), Pinia `^3.0.4`, `vue-router ^5.6.1`, `vue-i18n ^11.4.26`
- **Віджети та візуалізація:** Alpine.js `^3.17.6` (лише живі віджети дашборду), ECharts `^6.1.0` + `vue-echarts ^8.3.2`, Chart.js `^4.6.2`, `@tanstack/vue-table ^8.21.3`, `@vue-flow/core ^1.48.2`
- **Редактор і термінал:** `@guolao/vue-monaco-editor ^1.6.0`, `xterm ^5.3.0` + `@xterm/addon-fit` + `@xterm/addon-webgl`
- **Утиліти та PWA:** `zod ~3.23.8`, `lucide-vue-next ^1.0.0`, `vue-sonner ^2.0.9`, `qrcode ^1.5.4`, `vue-email ^0.8.11`, `vite-plugin-pwa ^1.3.0`
- **Обсяг кодової бази:** 128 файлів `.vue` та 173 файли `.ts`/`.js`/`.mjs` у каталозі `resources/`.
- **Примітка щодо застарілих залежностей:** невикористовувані пакети `grammy` залишаються у `package.json`, а дублювальні файли маршрутизатора (`resources/js/router/index.js` поряд з активним `index.ts`) зберігаються на час очищення.

## Теми та псевдоніми сумісності CSS

Інтерфейс підтримує режими **Світлий (Light)**, **Темний (Dark)** і **Системний (System)** для чотирьох тем оформлення. Історичні ідентифікатори в JS/Go/БД (`neon_blue`, `midnight`) відрізняються від канонічних імен CSS (`neon-blue`, `nebula`), тому `resources/css/themes.css` тепер містить відповідні псевдоніми селекторів для темного та світлого режимів:

| Джерело | Ідентифікатори тем |
| --- | --- |
| `resources/css/themes.css` (`data-theme="..."` + `data-mode="light"`) | `neon-blue` (псевдонім `neon_blue`), `nebula` (псевдонім `midnight`), `forest`, `sunset` |
| `resources/js/theme/themeCatalog.js`, `ThemeEngine.js`, `core-go/.../branding/application/service.go`, міграція `0003` | `neon_blue`, `midnight`, `forest`, `sunset` |

Перемикання світлої/темної теми в інтерфейсі працює у штатному режимі. Стилізація без мерехтіння (zero-flash) для світлого та темного режимів активна на сторінці `/login` (`a8d7e8e`).

## Локалізація (`resources/locales/`)

- **Локалі:** `en` (англійська), `ru` (російська), `uk` (українська)
- **Структура:** `resources/locales/{en,ru,uk}/{core,modules}/*.json` (усього 91 файл, **5 249 чинних кінцевих ключів**, 26 згенерованих бандлів на локаль із повним паритетом).
- **Завантажувач часу виконання:** `resources/js/plugins/i18n.ts` ліниво завантажує `./locales/{ru,en,uk}.ts`.

## Шаблони листів (`resources/emails/`)

Компілюються у шаблони Go (HTML/text), які використовують `novus-id` та `novus-panel`:

```bash
npm run emails:compile   # executes resources/emails/compile-go-templates.mjs
```

5 вбудованих шаблонів охоплюють сповіщення безпеки, OTP/підтвердження, відновлення пароля та повідомлення про обліковий запис.

## Відкладені фронтенд-модулі

Каталоги Vue та записи маршрутизатора існують для `Bots` (`/services/bots`), `Loader` (`/network/loader-studio`) і `Matrices` (`/matrices`), але всі три **виключені з `NAV_GROUPS`** у `AppShell.vue` та не мають активних маршрутів у Go-бекенді.
