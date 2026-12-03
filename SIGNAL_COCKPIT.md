---
tags:
- hub/signal_cockpit
asof: 2026-12-03
---
# Hermes Trading Signal Cockpit (2026-12-03)
Open interactive filterable table: [[SIGNAL_COCKPIT.base]]

## Quick Navigation Hubs
- [[HUB_MACRO_REGIME]] — Market Mood, Breadth, Fed/AI & Sector Heat
- [[HUB_SIGNAL_A_PLUS_LONG]] (2) — Early Institutional Longs (`#action/a_plus_long`)
- [[HUB_SIGNAL_CLEAN_SHORT]] (2) — Uncrowded Rollover Shorts (`#action/clean_short`)
- [[HUB_SIGNAL_SQUEEZE_VETO]] (56) — Put Squeeze Traps (`#signal/squeeze_veto`)
- [[HUB_SIGNAL_FILING_RISK]] (25) — SEC Item 1A Risk Rewrites (`#signal/filing_risk`)
- [[HUB_SIGNAL_SYMPATHY_RADAR]] (50 peers) — Lagging Sympathy Plays (`#signal/sympathy_lag`)

## Top-24 Active Board (GOLDEN & MIRAGE_SHORT)
| Ticker | Action | Tier | Net | Conv | d30 | SV% | DTC | P/C Vol | 5d EM | Div |
|---|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| [[HWM]] | `MONITOR` | GOLDEN | 88.2 | CHEAP_CONVEXITY | -6.26 | 38.76% | 2.73 | 0.4701 | 5.02% | -0.2773 |
| [[MDB]] | `MONITOR` | GOLDEN | 86.5 | CHEAP_CONVEXITY | -14.42 | 55.71% | 2.29 | 0.8642 | 8.04% | 0.0485 |
| [[SNDK]] | `VETO_SQUEEZE` | GOLDEN | 85.4 | CHEAP_CONVEXITY | 29.24 | 45.2% | 1.0 | 0.4108 | 13.2% | 0.1298 |
| [[TER]] | `MONITOR` | GOLDEN | 84.7 | CHEAP_CONVEXITY | -11.26 | 41.88% | 1.63 | 1.8964 | 10.58% | -0.0544 |
| [[AEHR]] | `VETO_SQUEEZE` | GOLDEN | 84.2 | CHEAP_CONVEXITY | 1.06 | 58.47% | 1.39 | 0.6452 | 14.98% | 0.2196 |
| [[QBTS]] | `VETO_SQUEEZE` | GOLDEN | 83.5 | CHEAP_CONVEXITY | 35.55 | 46.92% | 5.24 | 0.2975 | 12.23% | 0.0152 |
| [[LRCX]] | `MONITOR` | GOLDEN | 83.4 | CHEAP_CONVEXITY | 6.24 | 28.66% | 2.08 | 0.7429 | 8.94% | -0.0826 |
| [[STX]] | `MONITOR` | GOLDEN | 81.3 | CHEAP_CONVEXITY | -37.93 | 46.58% | 1.44 | 1.0371 | 10.72% | 0.0011 |
| [[WDC]] | `MONITOR` | GOLDEN | 78.8 | CHEAP_CONVEXITY | 17.56 | 40.92% | 2.25 | 1.0733 | 10.17% | -0.0247 |
| [[CRUS]] | `MONITOR` | GOLDEN | 78.5 | NO_DATA | 11.31 | 70.3% | 4.26 | 0.3043 | 5.43% | 0.1864 |
| [[OCTV]] | `UNCOVERED` | GOLDEN | 78.5 | NO_DATA | -- | -- | -- | -- | -- | -- |
| [[RMBS]] | `MONITOR` | GOLDEN | 78.5 | NO_DATA | -4.01 | 56.13% | 2.52 | 0.5894 | 10.45% | 0.3724 |
| [[APLD]] | `VETO_SQUEEZE` | MIRAGE_SHORT | -80.7 | CHEAP_CONVEXITY | 13.94 | 46.2% | 2.33 | 0.5178 | 12.78% | 0.0308 |
| [[GDS]] | `CLEAN_SHORT` | MIRAGE_SHORT | -80.8 | NO_DATA | -4.01 | 58.89% | 4.97 | 0.0893 | 13.4% | 0.2059 |
| [[VOYG]] | `UNCOVERED` | MIRAGE_SHORT | -80.8 | NO_DATA | -- | -- | -- | -- | -- | -- |
| [[AEVA]] | `UNCOVERED` | MIRAGE_SHORT | -80.8 | NO_DATA | -- | -- | -- | -- | -- | -- |
| [[SEDG]] | `MONITOR` | MIRAGE_SHORT | -81.6 | CHEAP_CONVEXITY | 11.13 | 57.62% | 3.52 | 0.618 | 11.13% | 0.1556 |
| [[UNIT]] | `UNCOVERED` | MIRAGE_SHORT | -82.7 | NO_DATA | -- | -- | -- | -- | -- | -- |
| [[FLNC]] | `VETO_SQUEEZE` | MIRAGE_SHORT | -83.0 | NO_DATA | 17.37 | 57.43% | 4.97 | 0.465 | 13.47% | 0.2533 |
| [[IONQ]] | `VETO_SQUEEZE` | MIRAGE_SHORT | -83.3 | CHEAP_CONVEXITY | 20.64 | 48.13% | 2.15 | 0.3647 | 11.96% | -0.2572 |
| [[WOLF]] | `VETO_SQUEEZE` | MIRAGE_SHORT | -83.9 | CHEAP_CONVEXITY | 16.33 | 43.07% | 9.72 | 0.5556 | 13.81% | 0.2687 |
| [[FTAI]] | `CLEAN_SHORT` | MIRAGE_SHORT | -84.5 | CHEAP_CONVEXITY | -23.11 | 42.74% | 3.29 | 0.2074 | 8.94% | 0.0514 |
| [[CBRS]] | `VETO_SQUEEZE` | MIRAGE_SHORT | -85.2 | CHEAP_CONVEXITY | 29.68 | 51.72% | 1.79 | 0.4938 | 13.06% | -0.2404 |
| [[CRWV]] | `VETO_SQUEEZE` | MIRAGE_SHORT | -86.4 | CHEAP_CONVEXITY | 64.29 | 53.48% | 1.15 | 1.168 | 13.47% | -0.0132 |

## Obsidian Graph View Copy-Paste Filters
- **Active Setups Only:** `tag:#action/a_plus_long OR tag:#action/clean_short OR tag:#action/veto_squeeze`
- **Squeeze Traps + Shorts:** `tag:#tier/mirage_short OR tag:#signal/squeeze_veto`
- **Early Longs + Sympathy Peers:** `tag:#action/a_plus_long OR tag:#signal/sympathy_lag`
- **Filing Risk + Active Board:** `tag:#signal/filing_risk AND (tag:#tier/golden OR tag:#tier/mirage_short)`
