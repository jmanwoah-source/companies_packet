---
ticker: HUBB
name: "Hubbell Incorporated"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 38.68
quant_composite_score: 69.34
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
s5_sv_pct: 59.57
s5_dtc: 5.55
s5_pc_vol: 5.0
s5_em_5d_pct: 3.92
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/energy_materials
- etf/grid
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 6d3ddb782ac3ae7aa94e036f1d3d0de12f69df9995882da613458641329ea726
---

# Hubbell Incorporated (HUBB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 38.68 / 69.34 |
| Market Cap | $23.50B (Sweet Spot $2B-$80B: Yes) |
| Price | 444.82 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.641 / 0.295 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3594 / 0.3552 / 1.012 |
| Primary 0.45d Spread / OI / DTE | 30.33% / 0 / 57 |
| 25d Skew Norm / 5d Delta | 0.0915 / -0.1222 |
| 25d Call Wing (Spread / OI) | 41.62% / 0.0 |
| 25d Put Wing (Spread / OI) | 52.81% / 0.0 |
| Risk Note |  | convexity_gate: spread 30.3%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 38, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (2.77%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ETN]], [[FPS]], [[NVT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 59.57% | 5.55 | 5.0 | 3.92% | None | 0.0 |

### PRO Anomalies
- **[high] `volume_drop_anomaly`:** HUBB shows unusual volume drop: 106.63K vs 429.37K average (0.2x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** HUBB price up 2.5% with lower than average volume (326.71K vs 458.41K average, 0.7x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** HUBB sentiment reads bullish (0.40) while the share price fell 1.8% on Dec 22
<!-- STAGE5_END -->
