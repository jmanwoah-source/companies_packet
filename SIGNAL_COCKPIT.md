---
tags:
- hub/signal_cockpit
asof: 2026-12-02
---
# Hermes Trading Signal Cockpit (2026-12-02)
Open interactive filterable table: [[SIGNAL_COCKPIT.base]]

## Quick Navigation Hubs
- [[HUB_MACRO_REGIME]] — Market Mood, Breadth, Fed/AI & Sector Heat
- [[HUB_SIGNAL_A_PLUS_LONG]] (0) — Early Institutional Longs (`#action/a_plus_long`)
- [[HUB_SIGNAL_CLEAN_SHORT]] (5) — Uncrowded Rollover Shorts (`#action/clean_short`)
- [[HUB_SIGNAL_SQUEEZE_VETO]] (36) — Put Squeeze Traps (`#signal/squeeze_veto`)
- [[HUB_SIGNAL_FILING_RISK]] (25) — SEC Item 1A Risk Rewrites (`#signal/filing_risk`)
- [[HUB_SIGNAL_SYMPATHY_RADAR]] (20 peers) — Lagging Sympathy Plays (`#signal/sympathy_lag`)

## Top-24 Active Board (GOLDEN & MIRAGE_SHORT)
| Ticker | Action | Tier | Net | Conv | d30 | SV% | DTC | P/C Vol | 5d EM | Div |
|---|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| [[NNE]] | `UNCOVERED` | GOLDEN | 81.4 | NO_DATA | -- | -- | -- | -- | -- | -- |
| [[CRUS]] | `MONITOR` | GOLDEN | 78.5 | NO_DATA | -18.46 | 76.28% | 4.26 | 5.75 | 5.23% | 0.215 |
| [[ENS]] | `VETO_SQUEEZE` | GOLDEN | 78.5 | NO_DATA | 14.63 | 63.78% | 3.36 | 0.3407 | 6.46% | 0.63 |
| [[HWM]] | `MONITOR` | GOLDEN | 78.5 | NO_DATA | -23.02 | 33.59% | 2.73 | 0.7153 | 5.43% | -0.1291 |
| [[OCTV]] | `UNCOVERED` | GOLDEN | 78.5 | NO_DATA | -- | -- | -- | -- | -- | -- |
| [[SNDK]] | `MONITOR` | GOLDEN | 78.5 | NO_DATA | -12.57 | 36.2% | 1.0 | 0.3969 | 13.81% | 0.0391 |
| [[AMTM]] | `UNCOVERED` | GOLDEN | 76.7 | NO_DATA | -- | -- | -- | -- | -- | -- |
| [[NTNX]] | `VETO_SQUEEZE` | GOLDEN | 76.7 | NO_DATA | 4.01 | 43.66% | 4.81 | 0.2719 | 6.53% | 0.3692 |
| [[NDSN]] | `MONITOR` | GOLDEN | 76.5 | NO_DATA | -25.35 | 78.32% | 4.4 | 3.1429 | 4.88% | 0.0 |
| [[LDOS]] | `MONITOR` | GOLDEN | 76.2 | NO_DATA | 4.73 | 53.84% | 2.64 | 0.3269 | 5.43% | -0.1433 |
| [[QBTS]] | `VETO_SQUEEZE` | GOLDEN | 76.2 | NO_DATA | 27.22 | 51.58% | 5.24 | 0.2412 | 13.2% | 0.0609 |
| [[MDB]] | `MONITOR` | GOLDEN | 75.9 | NO_DATA | -27.35 | 46.07% | 2.29 | 0.7475 | 11.27% | 0.1111 |
| [[NRGV]] | `UNCOVERED` | MIRAGE_SHORT | -79.8 | NO_DATA | -- | -- | -- | -- | -- | -- |
| [[VECO]] | `CLEAN_SHORT` | MIRAGE_SHORT | -79.9 | NO_DATA | -4.01 | 59.17% | 4.6 | 0.2593 | 10.72% | -0.1167 |
| [[XPEV]] | `CLEAN_SHORT` | MIRAGE_SHORT | -80.1 | NO_DATA | -7.94 | 44.33% | 5.11 | 0.3473 | 7.63% | -0.0634 |
| [[GDS]] | `CLEAN_SHORT` | MIRAGE_SHORT | -80.8 | NO_DATA | 0.0 | 72.41% | 4.97 | 0.4719 | 12.58% | -0.0083 |
| [[VOYG]] | `UNCOVERED` | MIRAGE_SHORT | -80.8 | NO_DATA | -- | -- | -- | -- | -- | -- |
| [[AEVA]] | `UNCOVERED` | MIRAGE_SHORT | -81.1 | NO_DATA | -- | -- | -- | -- | -- | -- |
| [[CRWV]] | `CLEAN_SHORT` | MIRAGE_SHORT | -81.4 | NO_DATA | -6.59 | 63.21% | 1.15 | 0.6039 | 13.61% | -0.0846 |
| [[WOLF]] | `VETO_SQUEEZE` | MIRAGE_SHORT | -82.3 | NO_DATA | 10.0 | 56.83% | 9.72 | 0.2862 | 14.09% | 0.2844 |
| [[FTAI]] | `CLEAN_SHORT` | MIRAGE_SHORT | -82.7 | NO_DATA | 0.0 | 62.89% | 3.29 | 0.1293 | 8.73% | None |
| [[UNIT]] | `UNCOVERED` | MIRAGE_SHORT | -82.7 | NO_DATA | -- | -- | -- | -- | -- | -- |
| [[FLNC]] | `VETO_SQUEEZE` | MIRAGE_SHORT | -83.0 | NO_DATA | 37.68 | 50.68% | 4.97 | 0.1713 | 15.19% | 0.238 |
| [[CBRS]] | `VETO_SQUEEZE` | MIRAGE_SHORT | -83.4 | NO_DATA | 56.03 | 49.78% | 1.79 | 0.4977 | 12.78% | -0.1533 |

## Obsidian Graph View Copy-Paste Filters
- **Active Setups Only:** `tag:#action/a_plus_long OR tag:#action/clean_short OR tag:#action/veto_squeeze`
- **Squeeze Traps + Shorts:** `tag:#tier/mirage_short OR tag:#signal/squeeze_veto`
- **Early Longs + Sympathy Peers:** `tag:#action/a_plus_long OR tag:#signal/sympathy_lag`
- **Filing Risk + Active Board:** `tag:#signal/filing_risk AND (tag:#tier/golden OR tag:#tier/mirage_short)`
