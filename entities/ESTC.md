---
ticker: ESTC
name: "Elastic N.V."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 58.75
quant_composite_score: 79.38
market_cap: 8462286118.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.01
s5_sv_pct: 61.96
s5_dtc: 2.63
s5_pc_vol: 0.668
s5_em_5d_pct: 7.36
s5_div: -0.142
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/ai_infra
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 5b3414582448469a9b623ed7abd1c2c1e354a6769d784896769d788f119b963b
---

# Elastic N.V. (ESTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 58.75 / 79.38 |
| Market Cap | $8.46B (Sweet Spot $2B-$80B: Yes) |
| Price | 80.06 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.829 / 0.256 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4866 / 0.5935 / 0.820 |
| Primary 0.45d Spread / OI / DTE | 111.76% / 469 / 38 |
| 25d Skew Norm / 5d Delta | -0.0419 / -0.0441 |
| 25d Call Wing (Spread / OI) | 78.90% / 164.0 |
| 25d Put Wing (Spread / OI) | 40.00% / 247.0 |
| Risk Note |  | convexity_gate: spread 111.8% |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-19 (days: -19, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.75%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[MDB]], [[SNOW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 61.96% | 2.63 | 0.6684 | 7.36% | -0.1419 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MDB]]

### PRO Anomalies
- **[medium] `trending_stock_bullish`:** ESTC is trending bullish with a 5.0% price move and positive sentiment shift
- **[medium] `analyst_target_divergence`:** Analyst mean target $101.96 was 28% above ESTC's recorded price of $79.60 (26 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ESTC surged to 185% of volume, well above its 20-day avg of 24%
<!-- STAGE5_END -->
