---
id: panel-core-frontend-i18n
cluster: novus-os
category: panel-core-panel-core-reference
order: 50
status: active
version: 0.12.1-dev
title: Frontend Stack, Themes & Localization
description: Vue 3.5 / Vite 8 / Tailwind CSS 4.3 frontend architecture, AppShell navigation,
  theme token discrepancy, i18n layout (5,249 keys), email compilation, and deferred
  modules.
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/reference/frontend-and-i18n.md
managed_by: sync_private_docs
---
# Frontend Stack, Themes & Localization

## Build-Time Stack (`package.json`)

Node.js (`>=26.1.0 <27`) is required **only at build time**; compiled assets are embedded inside `novus-panel` (`core-go/web/dist`) and `novus-id` (`core-go/internal/domains/novusid/web/dist`).

- **Core:** Vue `^3.5.47`, Vite `^8.4.1`, Tailwind CSS `^4.3.5` (`@tailwindcss/vite`), Pinia `^3.0.4`, `vue-router ^5.6.1`, `vue-i18n ^11.4.26`
- **Widgets / Visualizations:** Alpine.js `^3.17.6` (Dashboard live widgets only), ECharts `^6.1.0` + `vue-echarts ^8.3.2`, Chart.js `^4.6.2`, `@tanstack/vue-table ^8.21.3`, `@vue-flow/core ^1.48.2`
- **Editor & Terminal:** `@guolao/vue-monaco-editor ^1.6.0`, `xterm ^5.3.0` + `@xterm/addon-fit` + `@xterm/addon-webgl`
- **Utilities & PWA:** `zod ~3.23.8`, `lucide-vue-next ^1.0.0`, `vue-sonner ^2.0.9`, `qrcode ^1.5.4`, `vue-email ^0.8.11`, `vite-plugin-pwa ^1.3.0`
- **Size:** 128 `.vue` files and 173 `.ts`/`.js`/`.mjs` files under `resources/`.
- **Legacy dependency note:** unused `grammy` packages remain in `package.json` and dual router files (`resources/js/router/index.js` vs active `index.ts`) are retained during cleanup.

## Themes & CSS Compatibility Aliases

The UI supports **Light**, **Dark**, and **System** modes across four themes. Historical JS/Go/DB IDs (`neon_blue`, `midnight`) differ from canonical CSS names (`neon-blue`, `nebula`), so `resources/css/themes.css` now includes matching selector aliases for both dark and light modes:

| Source | Theme Identifiers |
| --- | --- |
| `resources/css/themes.css` (`data-theme="..."` + `data-mode="light"`) | `neon-blue` (alias `neon_blue`), `nebula` (alias `midnight`), `forest`, `sunset` |
| `resources/js/theme/themeCatalog.js`, `ThemeEngine.js`, `core-go/.../branding/application/service.go`, migration `0003` | `neon_blue`, `midnight`, `forest`, `sunset` |

Use Light/Dark toggling normally in the UI. Zero-flash light/dark styling is active on `/login` (`a8d7e8e`).

## Localization (`resources/locales/`)

- **Locales:** `en` (English), `ru` (Russian), `uk` (Ukrainian)
- **Layout:** `resources/locales/{en,ru,uk}/{core,modules}/*.json` (91 files total, **5,249 effective leaf keys**, 26 generated bundles per locale with full parity).
- **Runtime loader:** `resources/js/plugins/i18n.ts` lazy-loads `./locales/{ru,en,uk}.ts`.

## Email Templates (`resources/emails/`)

Compiled into Go HTML/text templates used by `novus-id` and `novus-panel`:

```bash
npm run emails:compile   # executes resources/emails/compile-go-templates.mjs
```

5 embedded templates cover security alerts, OTP/verification, password recovery, and account notifications.

## Deferred Frontend Modules

Vue directories and router entries exist for `Bots` (`/services/bots`), `Loader` (`/network/loader-studio`), and `Matrices` (`/matrices`), but all three are **excluded from `NAV_GROUPS`** in `AppShell.vue` and have no active Go backend routes.
