---
tags:
- hub/signal_cockpit
asof: 2026-12-04
---
# Hermes Trading Signal Cockpit (2026-12-04)
Open interactive filterable table: [[SIGNAL_COCKPIT.base]]

## Quick Navigation Hubs
- [[HUB_MACRO_REGIME]] — Market Mood, Breadth, Fed/AI & Sector Heat
- [[HUB_SIGNAL_A_PLUS_LONG]] (2) — Early Institutional Longs (`#action/a_plus_long`)
- [[HUB_SIGNAL_CLEAN_SHORT]] (3) — Uncrowded Rollover Shorts (`#action/clean_short`)
- [[HUB_SIGNAL_SQUEEZE_VETO]] (61) — Put Squeeze Traps (`#signal/squeeze_veto`)
- [[HUB_SIGNAL_FILING_RISK]] (23) — SEC Item 1A Risk Rewrites (`#signal/filing_risk`)
- [[HUB_SIGNAL_SYMPATHY_RADAR]] (62 peers) — Lagging Sympathy Plays (`#signal/sympathy_lag`)

## Top-24 Active Board (GOLDEN & MIRAGE_SHORT)
| Ticker | Action | Tier | Net | Conv | d30 | SV% | DTC | P/C Vol | 5d EM | Div |
|---|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| [[AEHR]] | `MONITOR` | GOLDEN | 93.8 | CHEAP_CONVEXITY | 5.53 | 41.56% | 1.39 | 0.2904 | 14.91% | 0.2852 |
| [[SNDK]] | `VETO_SQUEEZE` | GOLDEN | 93.6 | CHEAP_CONVEXITY | 70.1 | 45.27% | 1.0 | 0.5187 | 13.75% | 0.1686 |
| [[QBTS]] | `VETO_SQUEEZE` | GOLDEN | 93.5 | CHEAP_CONVEXITY | 16.42 | 62.42% | 5.24 | 0.1488 | 15.39% | -0.0059 |
| [[TER]] | `MONITOR` | GOLDEN | 93.2 | CHEAP_CONVEXITY | 1.03 | 44.89% | 1.63 | 0.9352 | 10.72% | -0.1202 |
| [[NNE]] | `UNCOVERED` | GOLDEN | 92.0 | NEUTRAL | -- | -- | -- | -- | -- | -- |
| [[MDB]] | `MONITOR` | GOLDEN | 91.8 | CHEAP_CONVEXITY | -15.48 | 34.86% | 2.29 | 0.6728 | 8.39% | 0.0893 |
| [[LRCX]] | `MONITOR` | GOLDEN | 91.6 | CHEAP_CONVEXITY | 13.08 | 26.03% | 2.08 | 0.8651 | 9.35% | 0.0727 |
| [[HWM]] | `VETO_SQUEEZE` | GOLDEN | 91.6 | CHEAP_CONVEXITY | 21.28 | 41.95% | 2.73 | 0.2058 | 4.88% | -0.3422 |
| [[STX]] | `MONITOR` | GOLDEN | 91.6 | CHEAP_CONVEXITY | 8.14 | 38.03% | 1.44 | 0.4275 | 11.0% | 0.1267 |
| [[WDC]] | `MONITOR` | GOLDEN | 88.9 | CHEAP_CONVEXITY | 22.88 | 44.5% | 2.25 | 0.9088 | 10.24% | 0.016 |
| [[OKLO]] | `MONITOR` | GOLDEN | 88.8 | CHEAP_CONVEXITY | 8.76 | 44.73% | 3.05 | 0.2048 | 11.82% | 0.217 |
| [[RMBS]] | `VETO_SQUEEZE` | GOLDEN | 87.5 | NO_DATA | 0.17 | 40.44% | 2.52 | 0.2401 | 9.35% | 0.3521 |
| [[SEDG]] | `VETO_SQUEEZE` | MIRAGE_SHORT | -73.8 | CHEAP_CONVEXITY | 30.05 | 49.99% | 3.52 | 0.5922 | 11.62% | 0.1219 |
| [[GDS]] | `MONITOR` | MIRAGE_SHORT | -74.7 | NO_DATA | 4.01 | 34.09% | 4.97 | 0.1852 | 13.06% | 0.28 |
| [[VOYG]] | `UNCOVERED` | MIRAGE_SHORT | -74.7 | NO_DATA | -- | -- | -- | -- | -- | -- |
| [[AEVA]] | `UNCOVERED` | MIRAGE_SHORT | -74.8 | NO_DATA | -- | -- | -- | -- | -- | -- |
| [[WOLF]] | `CLEAN_SHORT` | MIRAGE_SHORT | -76.6 | CHEAP_CONVEXITY | -22.4 | 38.23% | 9.72 | 0.2217 | 13.88% | 0.2687 |
| [[UNIT]] | `UNCOVERED` | MIRAGE_SHORT | -77.3 | NO_DATA | -- | -- | -- | -- | -- | -- |
| [[FLNC]] | `VETO_SQUEEZE` | MIRAGE_SHORT | -77.7 | NO_DATA | 30.78 | 52.71% | 4.97 | 0.0522 | 14.78% | 0.378 |
| [[CBRS]] | `VETO_SQUEEZE` | MIRAGE_SHORT | -78.5 | CHEAP_CONVEXITY | 22.4 | 47.62% | 1.79 | 0.3386 | 13.06% | -0.234 |
| [[APLD]] | `MONITOR` | MIRAGE_SHORT | -78.8 | CHEAP_CONVEXITY | 52.64 | 43.18% | 2.33 | 0.708 | 13.54% | 0.076 |
| [[IONQ]] | `CLEAN_SHORT` | MIRAGE_SHORT | -80.4 | CHEAP_CONVEXITY | -8.86 | 53.86% | 2.15 | 0.3178 | 13.88% | -0.3116 |
| [[FTAI]] | `CLEAN_SHORT` | MIRAGE_SHORT | -84.6 | CHEAP_CONVEXITY | -12.75 | 64.34% | 3.29 | 2.073 | 8.45% | -0.1077 |
| [[CRWV]] | `VETO_SQUEEZE` | MIRAGE_SHORT | -86.0 | CHEAP_CONVEXITY | 27.55 | 46.34% | 1.15 | 0.6851 | 13.13% | -0.0532 |

## Obsidian Graph View Copy-Paste Filters
- **Active Setups Only:** `tag:#action/a_plus_long OR tag:#action/clean_short OR tag:#action/veto_squeeze`
- **Squeeze Traps + Shorts:** `tag:#tier/mirage_short OR tag:#signal/squeeze_veto`
- **Early Longs + Sympathy Peers:** `tag:#action/a_plus_long OR tag:#signal/sympathy_lag`
- **Filing Risk + Active Board:** `tag:#signal/filing_risk AND (tag:#tier/golden OR tag:#tier/mirage_short)`
