---
ticker: SNOW
name: "Snowflake Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -46.72
quant_composite_score: 26.64
market_cap: 103437432000.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -3.05
s5_sv_pct: 51.3
s5_dtc: 3.66
s5_pc_vol: 0.589
s5_em_5d_pct: 7.77
s5_div: -0.165
s5_wc_mat: 0.154
s5_updated: "2026-12-04"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 94daa2c2450d5b44ee87d4e3bbd50b24b77a7b99239fbbddc8e29986465f733e
---

# Snowflake Inc. (SNOW)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -46.72 / 26.64 |
| Market Cap | $103.44B (Sweet Spot $2B-$80B: No) |
| Price | 293.19 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.412 / 0.842 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5237 / 0.6164 / 0.850 |
| Primary 0.45d Spread / OI / DTE | 20.09% / 32 / 49 |
| 25d Skew Norm / 5d Delta | -0.0277 / -0.1605 |
| 25d Call Wing (Spread / OI) | 41.74% / 30.0 |
| 25d Put Wing (Spread / OI) | 38.25% / 0.0 |
| Risk Note |  | convexity_gate: spread 20.1%; OI 32 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-02 (days: -3, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.55%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ESTC]], [[MDB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -3.05 | 51.3% | 3.66 | 0.5888 | 7.77% | -0.1654 | 0.154 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ESTC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $429.52 was 51% above SNOW's $283.61 price on Dec 4 (46 analysts)
- **[high] `mentions_3std_deviation`:** SNOW Mentions is significantly above, 4.2 standard deviations above baseline (current: 60.00, baseline: 13.21)
- **[medium] `sentisense_score_3std_deviation`:** SNOW SentiSense Score is significantly above, 3.0 standard deviations above baseline (current: 43.31, baseline: 7.77)
<!-- STAGE5_END -->
