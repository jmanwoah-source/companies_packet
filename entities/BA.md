---
ticker: BA
name: "The Boeing Company"
pillar: DEFENSE
tier: NEUTRAL
net_score: -77.57
quant_composite_score: 11.22
market_cap: 123891623620.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -61.75
s5_sv_pct: 38.26
s5_dtc: 2.82
s5_pc_vol: 3.733
s5_em_5d_pct: 4.13
s5_div: 0.015
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/defense
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
wiki_state_hash: ac3a4b3d2bf0335896c19ccc61e36a105b8c27c32fa5860f0f5734b67068acbb
---

# The Boeing Company (BA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -77.57 / 11.22 |
| Market Cap | $123.89B (Sweet Spot $2B-$80B: No) |
| Price | 156.34 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.128 / 1.007 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3507 / 0.3315 / 1.058 |
| Primary 0.45d Spread / OI / DTE | 6.50% / 3797 / 57 |
| 25d Skew Norm / 5d Delta | 0.0696 / 0.0169 |
| 25d Call Wing (Spread / OI) | 7.75% / 5264.0 |
| 25d Put Wing (Spread / OI) | 3.77% / 2779.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 33, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -61.75 | 38.26% | 2.82 | 3.7332 | 4.13% | 0.0148 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $229.75 was 42% above BA's recorded price of $161.19 (28 analysts)
- **[high] `options_pc_ratio_extreme`:** BA put/call volume ratio reached the 99th percentile of its 1-year range (3.73): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** BA price up 3.1% with significantly lower volume (0 vs 8.70M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
