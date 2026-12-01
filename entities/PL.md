---
ticker: PL
name: "Planet Labs PBC"
pillar: DEFENSE
tier: WATCHLIST
net_score: -61.42
quant_composite_score: 19.29
market_cap: 3811964800.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 62.86
s5_dtc: 4.55
s5_pc_vol: 0.439
s5_em_5d_pct: 21.23
s5_div: -0.182
s5_wc_mat: 0.182
s5_updated: "2026-11-29"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: fa8d95bdb04913e4c094186567746b809b4dacb63e9e4500738907c672327628
---

# Planet Labs PBC (PL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -61.42 / 19.29 |
| Market Cap | $3.81B (Sweet Spot $2B-$80B: Yes) |
| Price | 11.20 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.247 / 0.856 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.9485 / 1.0067 / 0.942 |
| Primary 0.45d Spread / OI / DTE | 66.67% / 71 / 46 |
| 25d Skew Norm / 5d Delta | 0.3510 / N/A |
| 25d Call Wing (Spread / OI) | 52.63% / 1989.0 |
| 25d Put Wing (Spread / OI) | 151.22% / 3040.0 |
| Risk Note |  | convexity_gate: spread 66.7%; OI 71 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-10 (days: 10, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: JEDI (3.01%), SHLD (0.48%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 62.86% | 4.55 | 0.4391 | 21.23% | -0.1823 | 0.182 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $29.23 sits 160% above current price $11.20 for PL (12 analysts)
- **[high] `options_iv_rank_spike`:** PL implied volatility is at an IV rank of 100 out of 100 for the past year (ATM IV 151%): the options market is pricing unusually large moves versus this stock's own history.
- **[medium] `options_skew_extreme`:** PL 25-delta skew flattened to the 2nd percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
<!-- STAGE5_END -->
