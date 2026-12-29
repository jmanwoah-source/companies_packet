---
ticker: HUBB
name: "Hubbell Incorporated"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 43.55
quant_composite_score: 71.78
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
s5_d30: 0.0
s5_sv_pct: 60.36
s5_dtc: 5.55
s5_pc_vol: 0.9
s5_em_5d_pct: 4.26
s5_div: 0.212
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/energy_materials
- etf/grid
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: c0e0fe46db2abe07f1927ca23fbceb1c154873df743cec48e17151edb6c0d88f
---

# Hubbell Incorporated (HUBB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 43.55 / 71.78 |
| Market Cap | $23.50B (Sweet Spot $2B-$80B: Yes) |
| Price | 444.82 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.688 / 0.291 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3542 / 0.3502 / 1.011 |
| Primary 0.45d Spread / OI / DTE | 23.08% / 0 / 52 |
| 25d Skew Norm / 5d Delta | 0.1011 / 0.0096 |
| 25d Call Wing (Spread / OI) | 83.72% / 1.0 |
| 25d Put Wing (Spread / OI) | 60.10% / 0.0 |
| Risk Note |  | convexity_gate: spread 23.1%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 35, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: GRID (2.77%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ETN]], [[FPS]], [[NVT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 60.36% | 5.55 | 0.9 | 4.26% | 0.2123 | 0.0 |

### PRO Anomalies
- **[high] `volume_drop_anomaly`:** HUBB shows unusual volume drop: 106.63K vs 429.37K average (0.2x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** HUBB price up 2.5% with lower than average volume (326.71K vs 458.41K average, 0.7x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** HUBB sentiment reads bullish (0.40) while the share price fell 1.8% on Dec 22
<!-- STAGE5_END -->
