---
ticker: STM
name: "STMicroelectronics N.V."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -77.23
quant_composite_score: 11.38
market_cap: 36835861647.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.72
s5_sv_pct: 42.59
s5_dtc: 1.0
s5_pc_vol: 0.351
s5_em_5d_pct: 7.7
s5_div: 0.031
s5_wc_mat: null
s5_updated: "2026-12-17"
tags:
- pillar/semi_subsystems
- etf/grid
- etf/qtum
- etf/smh
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 1c3bfc27be047488ad9b9a4bd3ee0842fe3b14e9259ec844f25801c44b79e3c3
---

# STMicroelectronics N.V. (STM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -77.23 / 11.38 |
| Market Cap | $36.84B (Sweet Spot $2B-$80B: Yes) |
| Price | 41.29 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.199 / 1.072 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5999 / 0.8990 / 0.667 |
| Primary 0.45d Spread / OI / DTE | 24.56% / 79 / 43 |
| 25d Skew Norm / 5d Delta | 0.1084 / -0.0433 |
| 25d Call Wing (Spread / OI) | 43.14% / 2.0 |
| 25d Put Wing (Spread / OI) | 70.42% / 12.0 |
| Risk Note |  | convexity_gate: spread 24.6%; OI 79 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-28 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (1.00%), QTUM (0.80%), GRID (0.04%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ADI]], [[MCHP]], [[NXPI]], [[ON]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.72 | 42.59% | 1.0 | 0.3508 | 7.7% | 0.0308 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ADI]], [[WOLF]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $67.19 was 53% above STM's recorded price of $43.84 (13 analysts)
- **[high] `mentions_3std_deviation`:** STM Mentions is significantly above, 4.7 standard deviations above baseline (current: 38.00, baseline: 7.56)
- **[high] `sentisense_score_3std_deviation`:** STM SentiSense Score is significantly above, 4.0 standard deviations above baseline (current: 53.16, baseline: 3.78)
<!-- STAGE5_END -->
