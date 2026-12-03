---
ticker: EMR
name: "Emerson Electric Co."
pillar: ENERGY_MATERIALS
tier: EMERGING_EDGE
net_score: 45.26
quant_composite_score: 72.63
market_cap: 89032294000.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -41.08
s5_sv_pct: 41.79
s5_dtc: 3.32
s5_pc_vol: 0.436
s5_em_5d_pct: 4.47
s5_div: 0.196
s5_wc_mat: 0.123
s5_updated: "2026-12-03"
tags:
- pillar/energy_materials
- etf/grid
- etf/robo
- mcap/mega_corridor
- tier/emerging_edge
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: bf75465a1eaf9be6c670ec239e5b8be04463ef68e434148791945b1d3da9755d
---

# Emerson Electric Co. (EMR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 45.26 / 72.63 |
| Market Cap | $89.03B (Sweet Spot $2B-$80B: No) |
| Price | 162.29 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.817 / 0.403 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3026 / 0.4407 / 0.687 |
| Primary 0.45d Spread / OI / DTE | 50.91% / 0 / 50 |
| 25d Skew Norm / 5d Delta | -0.0476 / -0.2838 |
| 25d Call Wing (Spread / OI) | 156.44% / 0.0 |
| 25d Put Wing (Spread / OI) | 118.64% / 0.0 |
| Risk Note |  | convexity_gate: spread 50.9%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: ROBO (1.84%), GRID (0.47%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ETN]], [[HON]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -41.08 | 41.79% | 3.32 | 0.4362 | 4.47% | 0.1956 | 0.123 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** EMR 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** EMR price up 3.2% with lower than average volume (1.50M vs 2.52M average, 0.6x), weak move that may not be sustainable
- **[medium] `sentiment_anomaly`:** EMR showing significant sentiment anomaly: -0.33 (2.1σ below its recent baseline)
<!-- STAGE5_END -->
