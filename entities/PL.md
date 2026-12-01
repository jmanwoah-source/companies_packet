---
ticker: PL
name: "Planet Labs PBC"
pillar: DEFENSE
tier: NEUTRAL
net_score: -58.01
quant_composite_score: 21.0
market_cap: 3811964800.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -9.54
s5_sv_pct: 60.2
s5_dtc: 4.55
s5_pc_vol: 0.198
s5_em_5d_pct: 12.03
s5_div: -0.138
s5_wc_mat: 0.182
s5_updated: "2026-12-01"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 4a564bdc1612d87a24bead57ea69b67139575a210b7f35f910b2db6452301b1d
---

# Planet Labs PBC (PL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -58.01 / 21.00 |
| Market Cap | $3.81B (Sweet Spot $2B-$80B: Yes) |
| Price | 11.20 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.373 / 0.936 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8607 / 1.0231 / 0.841 |
| Primary 0.45d Spread / OI / DTE | 18.18% / 71 / 45 |
| 25d Skew Norm / 5d Delta | 0.0308 / N/A |
| 25d Call Wing (Spread / OI) | 52.63% / 73.0 |
| 25d Put Wing (Spread / OI) | 40.00% / 3032.0 |
| Risk Note |  | convexity_gate: spread 18.2%; OI 71 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-10 (days: 9, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: JEDI (3.01%), SHLD (0.48%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.54 | 60.2% | 4.55 | 0.1984 | 12.03% | -0.1382 | 0.182 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $29.23 sits 148% above current price $11.75 for PL (12 analysts)
- **[high] `options_iv_rank_spike`:** PL implied volatility is at an IV rank of 100 out of 100 for the past year (ATM IV 151%): the options market is pricing unusually large moves versus this stock's own history.
- **[medium] `options_skew_extreme`:** PL 25-delta skew flattened to the 2nd percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
<!-- STAGE5_END -->
