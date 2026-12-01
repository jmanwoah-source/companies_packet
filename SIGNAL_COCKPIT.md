---
tags:
- hub/signal_cockpit
asof: 2026-12-01
---
# Hermes Trading Signal Cockpit (2026-12-01)
Open interactive filterable table: [[SIGNAL_COCKPIT.base]]

## Quick Navigation Hubs
- [[HUB_MACRO_REGIME]] — Market Mood, Breadth, Fed/AI & Sector Heat
- [[HUB_SIGNAL_A_PLUS_LONG]] (2) — Early Institutional Longs (`#action/a_plus_long`)
- [[HUB_SIGNAL_CLEAN_SHORT]] (4) — Uncrowded Rollover Shorts (`#action/clean_short`)
- [[HUB_SIGNAL_SQUEEZE_VETO]] (43) — Put Squeeze Traps (`#signal/squeeze_veto`)
- [[HUB_SIGNAL_FILING_RISK]] (24) — SEC Item 1A Risk Rewrites (`#signal/filing_risk`)
- [[HUB_SIGNAL_SYMPATHY_RADAR]] (37 peers) — Lagging Sympathy Plays (`#signal/sympathy_lag`)

## Top-24 Active Board (GOLDEN & MIRAGE_SHORT)
| Ticker | Action | Tier | Net | Conv | d30 | SV% | DTC | P/C Vol | 5d EM | Div |
|---|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| [[CRUS]] | `MONITOR` | GOLDEN | 86.7 | CHEAP_CONVEXITY | -10.44 | 56.34% | 4.26 | 0.12 | 5.64% | 0.215 |
| [[SNDK]] | `MONITOR` | GOLDEN | 86.7 | CHEAP_CONVEXITY | 5.45 | 30.13% | 1.0 | 0.6009 | 13.68% | -0.188 |
| [[AMTM]] | `UNCOVERED` | GOLDEN | 85.4 | CHEAP_CONVEXITY | -- | -- | -- | -- | -- | -- |
| [[NNE]] | `UNCOVERED` | GOLDEN | 85.4 | CHEAP_CONVEXITY | -- | -- | -- | -- | -- | -- |
| [[ENS]] | `VETO_SQUEEZE` | GOLDEN | 85.4 | CHEAP_CONVEXITY | 18.46 | 63.96% | 3.36 | 0.6563 | 6.67% | 0.6183 |
| [[HWM]] | `MONITOR` | GOLDEN | 85.4 | CHEAP_CONVEXITY | 7.93 | 47.2% | 2.73 | 0.4666 | 5.43% | -0.0672 |
| [[QBTS]] | `MONITOR` | GOLDEN | 84.9 | CHEAP_CONVEXITY | -5.5 | 47.22% | 5.24 | 0.206 | 11.96% | 0.0849 |
| [[AEHR]] | `MONITOR` | GOLDEN | 84.2 | CHEAP_CONVEXITY | -23.36 | 38.18% | 1.39 | 0.4089 | 16.43% | 0.2886 |
| [[NTNX]] | `MONITOR` | GOLDEN | 84.0 | CHEAP_CONVEXITY | 2.54 | 35.46% | 4.81 | 0.1867 | 6.67% | 0.3668 |
| [[TER]] | `MONITOR` | GOLDEN | 82.8 | CHEAP_CONVEXITY | 6.49 | 56.09% | 1.63 | 0.5998 | 11.0% | -0.1185 |
| [[RMBS]] | `VETO_SQUEEZE` | GOLDEN | 82.6 | CHEAP_CONVEXITY | 10.88 | 43.33% | 2.52 | 2.4688 | 11.07% | 0.5137 |
| [[QUBT]] | `VETO_SQUEEZE` | GOLDEN | 82.0 | CHEAP_CONVEXITY | 5.23 | 58.25% | 7.8 | 0.1338 | 13.13% | 0.2635 |
| [[VECO]] | `CLEAN_SHORT` | MIRAGE_SHORT | -83.2 | CHEAP_CONVEXITY | -8.03 | 52.51% | 4.6 | 0.4375 | 11.68% | 0.0778 |
| [[XPEV]] | `CLEAN_SHORT` | MIRAGE_SHORT | -83.7 | CHEAP_CONVEXITY | -6.34 | 43.05% | 5.11 | 0.4648 | 7.91% | -0.1721 |
| [[APLD]] | `MONITOR` | MIRAGE_SHORT | -83.9 | CHEAP_CONVEXITY | 25.36 | 40.62% | 2.33 | 0.4634 | 12.99% | 0.0309 |
| [[LUNR]] | `VETO_SQUEEZE` | MIRAGE_SHORT | -83.9 | CHEAP_CONVEXITY | 40.08 | 45.38% | 3.09 | 0.1658 | 12.65% | 0.1758 |
| [[AEVA]] | `UNCOVERED` | MIRAGE_SHORT | -84.5 | CHEAP_CONVEXITY | -- | -- | -- | -- | -- | -- |
| [[NRGV]] | `UNCOVERED` | MIRAGE_SHORT | -84.9 | CHEAP_CONVEXITY | -- | -- | -- | -- | -- | -- |
| [[VOYG]] | `UNCOVERED` | MIRAGE_SHORT | -85.8 | CHEAP_CONVEXITY | -- | -- | -- | -- | -- | -- |
| [[CRWV]] | `VETO_SQUEEZE` | MIRAGE_SHORT | -86.4 | CHEAP_CONVEXITY | 45.03 | 54.29% | 1.15 | 0.7795 | 14.23% | -0.0779 |
| [[FLNC]] | `VETO_SQUEEZE` | MIRAGE_SHORT | -86.5 | CHEAP_CONVEXITY | 56.74 | 50.11% | 4.97 | 0.3696 | 15.6% | 0.1994 |
| [[CBRS]] | `VETO_SQUEEZE` | MIRAGE_SHORT | -86.8 | CHEAP_CONVEXITY | 116.01 | 48.73% | 1.79 | 0.7799 | 13.33% | -0.0569 |
| [[WOLF]] | `CLEAN_SHORT` | MIRAGE_SHORT | -87.0 | CHEAP_CONVEXITY | -4.01 | 57.91% | 9.72 | 0.2955 | 14.64% | 0.4011 |
| [[FTAI]] | `CLEAN_SHORT` | MIRAGE_SHORT | -87.5 | CHEAP_CONVEXITY | -12.02 | 49.8% | 3.29 | 0.375 | 8.52% | None |

## Obsidian Graph View Copy-Paste Filters
- **Active Setups Only:** `tag:#action/a_plus_long OR tag:#action/clean_short OR tag:#action/veto_squeeze`
- **Squeeze Traps + Shorts:** `tag:#tier/mirage_short OR tag:#signal/squeeze_veto`
- **Early Longs + Sympathy Peers:** `tag:#action/a_plus_long OR tag:#signal/sympathy_lag`
- **Filing Risk + Active Board:** `tag:#signal/filing_risk AND (tag:#tier/golden OR tag:#tier/mirage_short)`
