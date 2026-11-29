---
tags:
- hub/signal_cockpit
asof: 2026-11-29
---
# Hermes Trading Signal Cockpit (2026-11-29)
Open interactive filterable table: [[SIGNAL_COCKPIT.base]]

## Quick Navigation Hubs
- [[HUB_MACRO_REGIME]] — Market Mood, Breadth, Fed/AI & Sector Heat
- [[HUB_SIGNAL_A_PLUS_LONG]] (3) — Early Institutional Longs (`#action/a_plus_long`)
- [[HUB_SIGNAL_CLEAN_SHORT]] (3) — Uncrowded Rollover Shorts (`#action/clean_short`)
- [[HUB_SIGNAL_SQUEEZE_VETO]] (32) — Put Squeeze Traps (`#signal/squeeze_veto`)
- [[HUB_SIGNAL_FILING_RISK]] (28) — SEC Item 1A Risk Rewrites (`#signal/filing_risk`)
- [[HUB_SIGNAL_SYMPATHY_RADAR]] (28 peers) — Lagging Sympathy Plays (`#signal/sympathy_lag`)

## Top-24 Active Board (GOLDEN & MIRAGE_SHORT)
| Ticker | Action | Tier | Net | Conv | d30 | SV% | DTC | P/C Vol | 5d EM | Div |
|---|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| [[HWM]] | `MONITOR` | GOLDEN | 85.4 | CHEAP_CONVEXITY | -3.8 | 49.74% | 2.73 | 0.5558 | 5.78% | -0.0424 |
| [[SNDK]] | `A_PLUS_LONG` | GOLDEN | 85.4 | CHEAP_CONVEXITY | 31.13 | 37.49% | 1.0 | 0.6068 | 15.46% | -0.22 |
| [[NDSN]] | `MONITOR` | GOLDEN | 83.8 | CHEAP_CONVEXITY | 0.0 | 67.62% | 4.4 | 1.0 | 4.88% | 0.0 |
| [[QBTS]] | `VETO_SQUEEZE` | GOLDEN | 83.5 | CHEAP_CONVEXITY | 17.38 | 52.13% | 5.24 | 0.2945 | 15.12% | 0.0162 |
| [[NTNX]] | `MONITOR` | GOLDEN | 81.0 | CHEAP_CONVEXITY | -1.23 | 33.89% | 4.81 | 0.2009 | 7.08% | 0.1651 |
| [[AMTM]] | `UNCOVERED` | GOLDEN | 78.4 | NEUTRAL | -- | -- | -- | -- | -- | -- |
| [[HII]] | `MONITOR` | GOLDEN | 78.3 | CHEAP_CONVEXITY | -22.65 | 42.76% | 2.72 | 0.3878 | 5.16% | None |
| [[GD]] | `MONITOR` | GOLDEN | 77.8 | CHEAP_CONVEXITY | 8.46 | 65.55% | 1.91 | 0.127 | 3.23% | -0.0181 |
| [[STX]] | `MONITOR` | GOLDEN | 77.8 | CHEAP_CONVEXITY | -4.01 | 24.88% | 1.44 | 1.2002 | 12.16% | 0.0295 |
| [[NNE]] | `UNCOVERED` | GOLDEN | 77.3 | CHEAP_CONVEXITY | -- | -- | -- | -- | -- | -- |
| [[JBTM]] | `MONITOR` | GOLDEN | 76.4 | CHEAP_CONVEXITY | 0.0 | 50.49% | 6.02 | None | 4.26% | None |
| [[RMBS]] | `MONITOR` | GOLDEN | 75.8 | CHEAP_CONVEXITY | -9.54 | 32.82% | 2.52 | 0.7511 | 11.48% | 0.4042 |
| [[VOYG]] | `UNCOVERED` | MIRAGE_SHORT | -84.4 | CHEAP_CONVEXITY | -- | -- | -- | -- | -- | -- |
| [[XPEV]] | `CLEAN_SHORT` | MIRAGE_SHORT | -85.2 | CHEAP_CONVEXITY | -10.72 | 36.66% | 5.11 | 0.4988 | 8.59% | -0.0236 |
| [[AEVA]] | `UNCOVERED` | MIRAGE_SHORT | -86.1 | CHEAP_CONVEXITY | -- | -- | -- | -- | -- | -- |
| [[FTAI]] | `MONITOR` | MIRAGE_SHORT | -86.2 | CHEAP_CONVEXITY | 9.63 | 45.56% | 3.29 | 0.6044 | 9.55% | None |
| [[APLD]] | `VETO_SQUEEZE` | MIRAGE_SHORT | -86.5 | CHEAP_CONVEXITY | 25.77 | 54.25% | 2.33 | 0.2033 | 15.74% | -0.1103 |
| [[LUNR]] | `VETO_SQUEEZE` | MIRAGE_SHORT | -86.5 | CHEAP_CONVEXITY | 5.9 | 56.46% | 3.09 | 0.1276 | 13.75% | 0.1584 |
| [[WOLF]] | `VETO_SQUEEZE` | MIRAGE_SHORT | -87.1 | CHEAP_CONVEXITY | 0.02 | 60.31% | 9.72 | 0.3215 | 16.01% | 0.2552 |
| [[VECO]] | `CLEAN_SHORT` | MIRAGE_SHORT | -87.3 | CHEAP_CONVEXITY | 0.0 | 55.58% | 4.6 | 0.25 | 10.79% | 0.0583 |
| [[NRGV]] | `UNCOVERED` | MIRAGE_SHORT | -87.5 | CHEAP_CONVEXITY | -- | -- | -- | -- | -- | -- |
| [[FLNC]] | `VETO_SQUEEZE` | MIRAGE_SHORT | -87.8 | CHEAP_CONVEXITY | 16.05 | 56.07% | 4.97 | 0.4327 | 16.08% | 0.1182 |
| [[CRWV]] | `VETO_SQUEEZE` | MIRAGE_SHORT | -88.7 | CHEAP_CONVEXITY | 30.73 | 54.02% | 1.15 | 0.7089 | 15.81% | 0.0276 |
| [[CBRS]] | `CLEAN_SHORT` | MIRAGE_SHORT | -89.9 | CHEAP_CONVEXITY | -5.24 | 44.47% | 1.79 | 0.3658 | 13.4% | -0.017 |

## Obsidian Graph View Copy-Paste Filters
- **Active Setups Only:** `tag:#action/a_plus_long OR tag:#action/clean_short OR tag:#action/veto_squeeze`
- **Squeeze Traps + Shorts:** `tag:#tier/mirage_short OR tag:#signal/squeeze_veto`
- **Early Longs + Sympathy Peers:** `tag:#action/a_plus_long OR tag:#signal/sympathy_lag`
- **Filing Risk + Active Board:** `tag:#signal/filing_risk AND (tag:#tier/golden OR tag:#tier/mirage_short)`
