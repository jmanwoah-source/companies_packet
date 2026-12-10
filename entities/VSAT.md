---
ticker: VSAT
name: "Viasat, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -78.86
quant_composite_score: 10.57
market_cap: 9936744045.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 7.78
s5_sv_pct: 74.15
s5_dtc: 6.72
s5_pc_vol: 0.091
s5_em_5d_pct: 13.47
s5_div: -0.22
s5_wc_mat: 0.0
s5_updated: "2026-12-10"
tags:
- pillar/ai_infra
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 16213de1551db5fb2e6c8ca4b0bd607896ee1c94c4065a426bb5da8d5549adc7
---

# Viasat, Inc. (VSAT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -78.86 / 10.57 |
| Market Cap | $9.94B (Sweet Spot $2B-$80B: Yes) |
| Price | 71.39 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.105 / 1.012 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.9931 / 0.8696 / 1.142 |
| Primary 0.45d Spread / OI / DTE | 33.04% / 467 / 36 |
| 25d Skew Norm / 5d Delta | -0.0974 / N/A |
| 25d Call Wing (Spread / OI) | 24.30% / 28170.0 |
| 25d Put Wing (Spread / OI) | 14.63% / 30205.0 |
| Risk Note |  | convexity_gate: spread 33.0% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[IRDM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 7.78 | 74.15% | 6.72 | 0.0912 | 13.47% | -0.2202 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[IRDM]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $107.64 was 53% above VSAT's recorded price of $70.31 (10 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on VSAT surged to 465% of volume, well above its 20-day avg of 24%
- **[high] `mentions_3std_deviation`:** VSAT Mentions is significantly above, 4.5 standard deviations above baseline (current: 28.00, baseline: 7.04)
<!-- STAGE5_END -->
