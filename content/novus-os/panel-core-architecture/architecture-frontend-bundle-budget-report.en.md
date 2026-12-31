---
id: panel-core-architecture-frontend-bundle-budget-report
cluster: novus-os
category: panel-core-architecture
order: 100
status: active
version: 0.12.1-dev
title: Frontend Bundle Budget Report
description: 'Overall status: PASS Dashboard status: WARN'
last_updated: '2026-12-31'
source_locale: en
locale: en
source_repo: SGC-NOVUS/panel-core
source_branch: GO
source_path: docs/architecture/frontend_bundle_budget_report.md
managed_by: sync_private_docs
---
# Frontend Bundle Budget Report

Overall status: PASS
Dashboard status: WARN

## Sources

- Manifest: /tmp/novus-panel-build/manifest.json
- Baseline: tools/quality/frontend_bundle_budget_baseline.json
- History: docs/architecture/frontend_bundle_budget_history.json
- Headroom percent: 10
- History snapshots: 12

## Global Metrics

| Metric | Current | Cap | Usage | Status |
|---|---:|---:|---:|---|
| totalJsBytes | 4.87 MiB (5102831) | 5.27 MiB (5530602) | 92.3% | PASS |
| totalCssBytes | 403.46 KiB (413138) | 440.23 KiB (450794) | 91.6% | PASS |
| largestJsBytes | 1.03 MiB (1076224) | 1.16 MiB (1213668) | 88.7% | PASS |

## Entry JS Budgets

| Metric | Current | Cap | Usage | Status |
|---|---:|---:|---:|---|
| entryJs:resources/js/app.js | 132.80 KiB (135983) | 136.00 KiB (139268) | 97.6% | PASS |
| entryJs:resources/js/setup.js | 51.57 KiB (52809) | 56.73 KiB (58088) | 90.9% | PASS |

## Entry CSS Budgets

| Metric | Current | Cap | Usage | Status |
|---|---:|---:|---:|---|
| entryCss:resources/js/app.js | 394.30 KiB (403760) | 430.15 KiB (440478) | 91.7% | PASS |
| entryCss:resources/js/setup.js | 379.74 KiB (388850) | 414.14 KiB (424077) | 91.7% | PASS |

## Budget Headroom Dashboard

| Metric | Current | Cap | Usage | Remaining Headroom | Risk |
|---|---:|---:|---:|---:|---|
| entryJs:resources/js/app.js | 132.80 KiB (135983) | 136.00 KiB (139268) | 97.6% | +3.21 KiB (+3285) | WATCH |
| totalJsBytes | 4.87 MiB (5102831) | 5.27 MiB (5530602) | 92.3% | +417.75 KiB (+427771) | WATCH |
| entryCss:resources/js/setup.js | 379.74 KiB (388850) | 414.14 KiB (424077) | 91.7% | +34.40 KiB (+35227) | OK |
| entryCss:resources/js/app.js | 394.30 KiB (403760) | 430.15 KiB (440478) | 91.7% | +35.86 KiB (+36718) | OK |
| totalCssBytes | 403.46 KiB (413138) | 440.23 KiB (450794) | 91.6% | +36.77 KiB (+37656) | OK |
| entryJs:resources/js/setup.js | 51.57 KiB (52809) | 56.73 KiB (58088) | 90.9% | +5.16 KiB (+5279) | OK |
| largestJsBytes | 1.03 MiB (1076224) | 1.16 MiB (1213668) | 88.7% | +134.22 KiB (+137444) | OK |

- Usage risk thresholds: WATCH >= 92% · CRITICAL >= 98%
- Metrics at WATCH/CRITICAL: 2
- Metrics with invalid caps: 0

## Growth Signals (Latest Snapshot Delta)

- Current snapshot commit: 672f4aea7200
- Previous snapshot commit: bb1456879f5b
| Metric | Previous | Current | Delta | Delta % | Warn Threshold | Fail Threshold | Signal |
|---|---:|---:|---:|---:|---:|---:|---|
| totalJsBytes | 4.84 MiB (5073132) | 4.87 MiB (5102831) | +29.00 KiB (+29699) | +0.59% | 3% | 8% | OK |
| totalCssBytes | 401.53 KiB (411162) | 403.46 KiB (413138) | +1.93 KiB (+1976) | +0.48% | 3% | 8% | OK |
| largestJsBytes | 1.06 MiB (1113483) | 1.03 MiB (1076224) | -37259 B (-37259) | -3.35% | 3% | 8% | OK |

- Growth thresholds: WARN > 3% · FAIL > 8%
- Growth warnings/failures: 0

## Top 12 JS Assets

| # | Asset | Size |
|---:|---|---:|
| 1 | assets/pwa-B7E_2Wfp.js | 1.03 MiB (1076224) |
| 2 | assets/module-overview-BR_ceB5M.js | 511.19 KiB (523455) |
| 3 | assets/module-websites-CXQ578Vz.js | 449.32 KiB (460103) |
| 4 | assets/module-bots-DRPUQtPi.js | 410.88 KiB (420746) |
| 5 | assets/route-terminal-COvZnTO6.js | 384.14 KiB (393364) |
| 6 | assets/module-services-ui-BQxFYDLL.js | 256.12 KiB (262270) |
| 7 | assets/module-nodes-KIffFSNN.js | 181.75 KiB (186109) |
| 8 | assets/module-services-overlays-DtAxitFg.js | 171.26 KiB (175370) |
| 9 | assets/module-settings-BYyQ3mA1.js | 159.99 KiB (163826) |
| 10 | assets/module-services-detail-tabs-zTIBo_5E.js | 147.14 KiB (150667) |
| 11 | assets/app-D1nT5TcY.js | 132.80 KiB (135983) |
| 12 | assets/module-backups-C-zuf5Sr.js | 131.25 KiB (134403) |

## Trend Snapshots (Last 8)

| # | Commit | Total JS | Delta JS | Total CSS | Delta CSS | Largest JS | Status |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | 5b9552e22176 | 4.69 MiB (4918524) | n/a | 326.66 KiB (334504) | n/a | 815.08 KiB (834644) | PASS |
| 2 | e9982488c9c8 | 4.71 MiB (4940170) | +21.14 KiB (0.4%) | 326.66 KiB (334504) | 0 B (0.0%) | 815.32 KiB (834885) | PASS |
| 3 | 58ca53a5af1c | 4.73 MiB (4956212) | +15.67 KiB (0.3%) | 329.79 KiB (337706) | +3.13 KiB (1.0%) | 815.45 KiB (835021) | PASS |
| 4 | 45dee3385fb1 | 3.98 MiB (4169148) | -787064 B (-15.9%) | 337.02 KiB (345107) | +7.23 KiB (2.2%) | 893.07 KiB (914508) | PASS |
| 5 | 9c7a18228d03 | 4.79 MiB (5027820) | +838.55 KiB (20.6%) | 400.21 KiB (409812) | +63.19 KiB (18.7%) | 1.05 MiB (1103334) | PASS |
| 6 | 8e19b91a8ec1 | 4.83 MiB (5069027) | +40.24 KiB (0.8%) | 401.53 KiB (411162) | +1.32 KiB (0.3%) | 1.06 MiB (1113483) | PASS |
| 7 | bb1456879f5b | 4.84 MiB (5073132) | +4.01 KiB (0.1%) | 401.53 KiB (411162) | 0 B (0.0%) | 1.06 MiB (1113483) | PASS |
| 8 | 672f4aea7200 | 4.87 MiB (5102831) | +29.00 KiB (0.6%) | 403.46 KiB (413138) | +1.93 KiB (0.5%) | 1.03 MiB (1076224) | PASS |

## Gate Outcome

- Budget metrics are within configured caps.
- Dashboard has active warnings/failures; see Budget Headroom Dashboard and Growth Signals sections.

## Refresh Commands

```bash
npm run --silent build:ci
node tools/quality/frontend_bundle_budget_check.mjs
node tools/quality/frontend_bundle_budget_history_update.mjs
node tools/quality/frontend_bundle_budget_report.mjs
```
