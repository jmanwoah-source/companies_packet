---
tags:
- hub/signal_cockpit
asof: 2026-11-30
---
# Hermes Trading Signal Cockpit (2026-11-30)
Open interactive filterable table: [[SIGNAL_COCKPIT.base]]

## Quick Navigation Hubs
- [[HUB_MACRO_REGIME]] — Market Mood, Breadth, Fed/AI & Sector Heat
- [[HUB_SIGNAL_A_PLUS_LONG]] (3) — Early Institutional Longs (`#action/a_plus_long`)
- [[HUB_SIGNAL_CLEAN_SHORT]] (2) — Uncrowded Rollover Shorts (`#action/clean_short`)
- [[HUB_SIGNAL_SQUEEZE_VETO]] (32) — Put Squeeze Traps (`#signal/squeeze_veto`)
- [[HUB_SIGNAL_FILING_RISK]] (28) — SEC Item 1A Risk Rewrites (`#signal/filing_risk`)
- [[HUB_SIGNAL_SYMPATHY_RADAR]] (26 peers) — Lagging Sympathy Plays (`#signal/sympathy_lag`)

## Top-24 Active Board (GOLDEN & MIRAGE_SHORT)
| Ticker | Action | Tier | Net | Conv | d30 | SV% | DTC | P/C Vol | 5d EM | Div |
|---|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| [[CRUS]] | `CAUTION_CROWDED` | GOLDEN | 86.7 | CHEAP_CONVEXITY | -8.03 | 84.01% | 4.26 | 0.2326 | 5.98% | 0.1479 |
| [[SNDK]] | `A_PLUS_LONG` | GOLDEN | 86.7 | CHEAP_CONVEXITY | 32.45 | 30.13% | 1.0 | 0.6068 | 15.46% | -0.3167 |
| [[ENS]] | `MONITOR` | GOLDEN | 85.4 | CHEAP_CONVEXITY | -1.23 | 68.18% | 3.36 | 1.1053 | 6.81% | None |
| [[HWM]] | `MONITOR` | GOLDEN | 85.4 | CHEAP_CONVEXITY | -3.8 | 49.74% | 2.73 | 0.5558 | 5.78% | -0.0424 |
| [[NNE]] | `UNCOVERED` | GOLDEN | 83.8 | CHEAP_CONVEXITY | -- | -- | -- | -- | -- | -- |
| [[NDSN]] | `MONITOR` | GOLDEN | 83.8 | CHEAP_CONVEXITY | 0.0 | 67.62% | 4.4 | 1.0 | 4.88% | 0.0 |
| [[WLDN]] | `UNCOVERED` | GOLDEN | 83.6 | CHEAP_CONVEXITY | -- | -- | -- | -- | -- | -- |
| [[QBTS]] | `MONITOR` | GOLDEN | 83.5 | CHEAP_CONVEXITY | -4.46 | 47.22% | 5.24 | 0.206 | 11.96% | 0.0707 |
| [[STX]] | `MONITOR` | GOLDEN | 81.3 | CHEAP_CONVEXITY | -4.01 | 24.88% | 1.44 | 1.2002 | 12.16% | 0.0295 |
| [[NTNX]] | `MONITOR` | GOLDEN | 81.0 | CHEAP_CONVEXITY | -1.23 | 33.89% | 4.81 | 0.2009 | 7.08% | 0.1651 |
| [[PRIM]] | `VETO_SQUEEZE` | GOLDEN | 80.1 | CHEAP_CONVEXITY | 0.0 | 27.47% | 2.61 | 1.3333 | 11.34% | 0.3889 |
| [[BIDU]] | `MONITOR` | GOLDEN | 79.6 | CHEAP_CONVEXITY | 8.83 | 54.04% | 4.06 | 0.2798 | 7.22% | -0.1128 |
| [[IONQ]] | `MONITOR` | MIRAGE_SHORT | -83.3 | CHEAP_CONVEXITY | 7.6 | 46.7% | 2.15 | 0.3362 | 12.78% | 0.1806 |
| [[XPEV]] | `CLEAN_SHORT` | MIRAGE_SHORT | -83.7 | CHEAP_CONVEXITY | -10.72 | 36.66% | 5.11 | 0.4988 | 8.59% | -0.0236 |
| [[LUNR]] | `VETO_SQUEEZE` | MIRAGE_SHORT | -83.9 | CHEAP_CONVEXITY | 5.9 | 56.46% | 3.09 | 0.1276 | 13.75% | 0.1584 |
| [[VOYG]] | `UNCOVERED` | MIRAGE_SHORT | -84.4 | CHEAP_CONVEXITY | -- | -- | -- | -- | -- | -- |
| [[AEVA]] | `UNCOVERED` | MIRAGE_SHORT | -85.0 | CHEAP_CONVEXITY | -- | -- | -- | -- | -- | -- |
| [[FTAI]] | `MONITOR` | MIRAGE_SHORT | -86.2 | CHEAP_CONVEXITY | 9.63 | 45.56% | 3.29 | 0.6044 | 9.55% | None |
| [[CRWV]] | `VETO_SQUEEZE` | MIRAGE_SHORT | -86.4 | CHEAP_CONVEXITY | 41.38 | 54.29% | 1.15 | 0.7795 | 14.23% | -0.0815 |
| [[WOLF]] | `VETO_SQUEEZE` | MIRAGE_SHORT | -87.1 | CHEAP_CONVEXITY | 0.02 | 60.31% | 9.72 | 0.3215 | 16.01% | 0.2552 |
| [[VECO]] | `CLEAN_SHORT` | MIRAGE_SHORT | -87.3 | CHEAP_CONVEXITY | 0.0 | 55.58% | 4.6 | 0.25 | 10.79% | 0.0583 |
| [[NRGV]] | `UNCOVERED` | MIRAGE_SHORT | -87.3 | CHEAP_CONVEXITY | -- | -- | -- | -- | -- | -- |
| [[CBRS]] | `VETO_SQUEEZE` | MIRAGE_SHORT | -88.1 | CHEAP_CONVEXITY | 31.78 | 48.73% | 1.79 | 0.7799 | 13.33% | 0.1422 |
| [[FLNC]] | `VETO_SQUEEZE` | MIRAGE_SHORT | -89.8 | CHEAP_CONVEXITY | 16.05 | 56.07% | 4.97 | 0.4327 | 16.08% | 0.1182 |

## Obsidian Graph View Copy-Paste Filters
- **Active Setups Only:** `tag:#action/a_plus_long OR tag:#action/clean_short OR tag:#action/veto_squeeze`
- **Squeeze Traps + Shorts:** `tag:#tier/mirage_short OR tag:#signal/squeeze_veto`
- **Early Longs + Sympathy Peers:** `tag:#action/a_plus_long OR tag:#signal/sympathy_lag`
- **Filing Risk + Active Board:** `tag:#signal/filing_risk AND (tag:#tier/golden OR tag:#tier/mirage_short)`
