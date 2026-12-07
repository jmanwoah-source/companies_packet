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
- [[HUB_SIGNAL_CLEAN_SHORT]] (1) — Uncrowded Rollover Shorts (`#action/clean_short`)
- [[HUB_SIGNAL_SQUEEZE_VETO]] (38) — Put Squeeze Traps (`#signal/squeeze_veto`)
- [[HUB_SIGNAL_FILING_RISK]] (23) — SEC Item 1A Risk Rewrites (`#signal/filing_risk`)
- [[HUB_SIGNAL_SYMPATHY_RADAR]] (26 peers) — Lagging Sympathy Plays (`#signal/sympathy_lag`)

## Top-24 Active Board (GOLDEN & MIRAGE_SHORT)
| Ticker | Action | Tier | Net | Conv | d30 | SV% | DTC | P/C Vol | 5d EM | Div |
|---|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| [[SNDK]] | `MONITOR` | GOLDEN | 93.6 | CHEAP_CONVEXITY | 2.56 | 44.61% | 1.0 | 0.5429 | 15.05% | 0.0278 |
| [[TER]] | `MONITOR` | GOLDEN | 90.3 | CHEAP_CONVEXITY | 0.0 | 41.54% | 1.63 | 0.8487 | 11.07% | 0.0599 |
| [[XPEV]] | `CLEAN_SHORT` | MIRAGE_SHORT | -73.7 | NO_DATA | -16.16 | 51.56% | 5.11 | 0.2924 | 7.63% | 0.0779 |

## Obsidian Graph View Copy-Paste Filters
- **Active Setups Only:** `tag:#action/a_plus_long OR tag:#action/clean_short OR tag:#action/veto_squeeze`
- **Squeeze Traps + Shorts:** `tag:#tier/mirage_short OR tag:#signal/squeeze_veto`
- **Early Longs + Sympathy Peers:** `tag:#action/a_plus_long OR tag:#signal/sympathy_lag`
- **Filing Risk + Active Board:** `tag:#signal/filing_risk AND (tag:#tier/golden OR tag:#tier/mirage_short)`
