---
ticker: HUBB
name: "Hubbell Incorporated"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 38.29
quant_composite_score: 69.15
market_cap: 23502064700.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 1.87
s5_sv_pct: 59.2
s5_dtc: 5.55
s5_pc_vol: 0.118
s5_em_5d_pct: 4.06
s5_div: 0.044
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/energy_materials
- etf/grid
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 8e0b86f10e80d9917ec8613ae94b201be13936da3c252f76c0551e518c23c959
---

# Hubbell Incorporated (HUBB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 38.29 / 69.15 |
| Market Cap | $23.50B (Sweet Spot $2B-$80B: Yes) |
| Price | 444.82 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.688 / 0.345 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3637 / 0.3482 / 1.045 |
| Primary 0.45d Spread / OI / DTE | 36.05% / 9 / 51 |
| 25d Skew Norm / 5d Delta | 0.1361 / 0.0446 |
| 25d Call Wing (Spread / OI) | 112.12% / 1.0 |
| 25d Put Wing (Spread / OI) | 74.24% / 0.0 |
| Risk Note |  | convexity_gate: spread 36.0%; OI 9 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 34, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: GRID (2.77%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ETN]], [[FPS]], [[NVT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.87 | 59.2% | 5.55 | 0.1176 | 4.06% | 0.0442 | 0.0 |

### PRO Anomalies
- **[medium] `volume_drop_anomaly`:** HUBB shows unusual volume drop: 193.94K vs 407.09K average (0.5x normal), indicating decreased interest or consolidation phase
- **[high] `volume_drop_anomaly`:** HUBB shows unusual volume drop: 106.63K vs 429.37K average (0.2x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** HUBB price up 2.5% with lower than average volume (326.71K vs 458.41K average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
