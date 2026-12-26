---
tags:
- hub/signal_cockpit
asof: 2026-12-25
---
# Hermes Trading Signal Cockpit (2026-12-25)
Open interactive filterable table: [[SIGNAL_COCKPIT.base]]

## Quick Navigation Hubs
- [[HUB_MACRO_REGIME]] — Market Mood, Breadth, Fed/AI & Sector Heat
- [[HUB_SIGNAL_A_PLUS_LONG]] (0) — Early Institutional Longs (`#action/a_plus_long`)
- [[HUB_SIGNAL_CLEAN_SHORT]] (0) — Uncrowded Rollover Shorts (`#action/clean_short`)
- [[HUB_SIGNAL_SQUEEZE_VETO]] (35) — Put Squeeze Traps (`#signal/squeeze_veto`)
- [[HUB_SIGNAL_FILING_RISK]] (46) — SEC Item 1A Risk Rewrites (`#signal/filing_risk`)
- [[HUB_SIGNAL_SYMPATHY_RADAR]] (33 peers) — Lagging Sympathy Plays (`#signal/sympathy_lag`)

## Top-24 Active Board (GOLDEN & MIRAGE_SHORT)
| Ticker | Action | Tier | Net | Conv | d30 | SV% | DTC | P/C Vol | 5d EM | Div |
|---|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| [[FLNC]] | `VETO_SQUEEZE` | MIRAGE_SHORT | -80.0 | NEUTRAL | 0.7 | 46.99% | 5.78 | 0.2225 | 13.54% | 0.7292 |

## Obsidian Graph View Copy-Paste Filters
- **Active Setups Only:** `tag:#action/a_plus_long OR tag:#action/clean_short OR tag:#action/veto_squeeze`
- **Squeeze Traps + Shorts:** `tag:#tier/mirage_short OR tag:#signal/squeeze_veto`
- **Early Longs + Sympathy Peers:** `tag:#action/a_plus_long OR tag:#signal/sympathy_lag`
- **Filing Risk + Active Board:** `tag:#signal/filing_risk AND (tag:#tier/golden OR tag:#tier/mirage_short)`
