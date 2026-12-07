---
tags:
- hub/signal_cockpit
asof: 2026-12-07
---
# Hermes Trading Signal Cockpit (2026-12-07)
Open interactive filterable table: [[SIGNAL_COCKPIT.base]]

## Quick Navigation Hubs
- [[HUB_MACRO_REGIME]] — Market Mood, Breadth, Fed/AI & Sector Heat
- [[HUB_SIGNAL_A_PLUS_LONG]] (1) — Early Institutional Longs (`#action/a_plus_long`)
- [[HUB_SIGNAL_CLEAN_SHORT]] (5) — Uncrowded Rollover Shorts (`#action/clean_short`)
- [[HUB_SIGNAL_SQUEEZE_VETO]] (38) — Put Squeeze Traps (`#signal/squeeze_veto`)
- [[HUB_SIGNAL_FILING_RISK]] (23) — SEC Item 1A Risk Rewrites (`#signal/filing_risk`)
- [[HUB_SIGNAL_SYMPATHY_RADAR]] (26 peers) — Lagging Sympathy Plays (`#signal/sympathy_lag`)

## Top-24 Active Board (GOLDEN & MIRAGE_SHORT)
| Ticker | Action | Tier | Net | Conv | d30 | SV% | DTC | P/C Vol | 5d EM | Div |
|---|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| [[AEHR]] | `MONITOR` | GOLDEN | 93.8 | CHEAP_CONVEXITY | -8.03 | 45.95% | 1.39 | 1.3039 | 15.67% | 0.2394 |
| [[SNDK]] | `MONITOR` | GOLDEN | 93.6 | CHEAP_CONVEXITY | 2.56 | 44.61% | 1.0 | 0.5429 | 15.05% | 0.0278 |
| [[MDB]] | `MONITOR` | GOLDEN | 92.7 | CHEAP_CONVEXITY | -6.72 | 40.12% | 2.29 | 0.5871 | 8.25% | 0.0151 |
| [[TER]] | `MONITOR` | GOLDEN | 92.3 | CHEAP_CONVEXITY | 0.0 | 41.54% | 1.63 | 0.8487 | 11.07% | 0.0599 |
| [[QBTS]] | `VETO_SQUEEZE` | GOLDEN | 91.4 | CHEAP_CONVEXITY | 35.1 | 56.92% | 5.24 | 0.6737 | 16.77% | 0.0498 |
| [[STX]] | `MONITOR` | GOLDEN | 90.3 | CHEAP_CONVEXITY | 0.0 | 26.9% | 1.44 | 0.7347 | 11.2% | 0.2189 |
| [[LRCX]] | `MONITOR` | GOLDEN | 90.2 | CHEAP_CONVEXITY | 5.88 | 19.83% | 2.08 | 1.1189 | 9.9% | 0.1382 |
| [[TSEM]] | `MONITOR` | GOLDEN | 88.8 | CHEAP_CONVEXITY | 5.53 | 62.73% | 1.61 | 1.7083 | 12.1% | None |
| [[WDC]] | `MONITOR` | GOLDEN | 88.8 | CHEAP_CONVEXITY | -6.24 | 42.68% | 2.25 | 1.3541 | 10.58% | 0.0506 |
| [[SAIC]] | `UNCOVERED` | GOLDEN | 88.4 | NO_DATA | -- | -- | -- | -- | -- | -- |
| [[QUBT]] | `VETO_SQUEEZE` | GOLDEN | 88.2 | CHEAP_CONVEXITY | 2.8 | 52.58% | 7.8 | 0.8213 | 17.32% | 0.1077 |
| [[RMBS]] | `VETO_SQUEEZE` | GOLDEN | 87.5 | NO_DATA | 4.01 | 46.95% | 2.52 | 0.6402 | 10.24% | 0.11 |
| [[SEDG]] | `CLEAN_SHORT` | MIRAGE_SHORT | -73.5 | NEUTRAL | -4.01 | 62.57% | 3.52 | 0.6551 | 11.89% | 0.1499 |
| [[QMCO]] | `VETO_SQUEEZE` | MIRAGE_SHORT | -74.7 | NO_DATA | 17.54 | 22.34% | 3.27 | 0.2371 | 15.74% | None |
| [[VOYG]] | `UNCOVERED` | MIRAGE_SHORT | -74.7 | NO_DATA | -- | -- | -- | -- | -- | -- |
| [[AEVA]] | `UNCOVERED` | MIRAGE_SHORT | -74.8 | NO_DATA | -- | -- | -- | -- | -- | -- |
| [[MCHP]] | `CLEAN_SHORT` | MIRAGE_SHORT | -75.5 | CHEAP_CONVEXITY | -4.01 | 50.51% | 1.83 | 0.1794 | 8.11% | -0.4213 |
| [[UNIT]] | `UNCOVERED` | MIRAGE_SHORT | -77.3 | NO_DATA | -- | -- | -- | -- | -- | -- |
| [[FLNC]] | `VETO_SQUEEZE` | MIRAGE_SHORT | -77.7 | NO_DATA | 14.09 | 50.85% | 4.97 | 0.1498 | 15.05% | 0.3492 |
| [[WOLF]] | `CLEAN_SHORT` | MIRAGE_SHORT | -79.8 | CHEAP_CONVEXITY | -3.32 | 46.17% | 9.72 | 0.7874 | 13.95% | -0.155 |
| [[CRWV]] | `MONITOR` | MIRAGE_SHORT | -83.2 | CHEAP_CONVEXITY | 3.49 | 60.72% | 1.15 | 1.1641 | 14.3% | 0.0814 |
| [[CBRS]] | `VETO_SQUEEZE` | MIRAGE_SHORT | -83.4 | CHEAP_CONVEXITY | 22.64 | 46.38% | 1.79 | 0.4047 | 14.23% | -0.0874 |
| [[FTAI]] | `CLEAN_SHORT` | MIRAGE_SHORT | -84.6 | CHEAP_CONVEXITY | -9.54 | 65.83% | 3.29 | 0.075 | 8.87% | -0.0877 |
| [[XPEV]] | `CLEAN_SHORT` | MIRAGE_SHORT | -84.7 | CHEAP_CONVEXITY | -16.16 | 51.56% | 5.11 | 0.2924 | 7.63% | 0.0779 |

## Obsidian Graph View Copy-Paste Filters
- **Active Setups Only:** `tag:#action/a_plus_long OR tag:#action/clean_short OR tag:#action/veto_squeeze`
- **Squeeze Traps + Shorts:** `tag:#tier/mirage_short OR tag:#signal/squeeze_veto`
- **Early Longs + Sympathy Peers:** `tag:#action/a_plus_long OR tag:#signal/sympathy_lag`
- **Filing Risk + Active Board:** `tag:#signal/filing_risk AND (tag:#tier/golden OR tag:#tier/mirage_short)`
