---
ticker: ENPH
name: "Enphase Energy, Inc."
pillar: ENERGY_MATERIALS
tier: EMERGING_EDGE
net_score: 51.93
quant_composite_score: 75.96
market_cap: 2869890660.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -12.74
s5_sv_pct: 41.32
s5_dtc: 3.59
s5_pc_vol: 0.646
s5_em_5d_pct: 9.55
s5_div: 0.331
s5_wc_mat: 0.097
s5_updated: "2026-12-03"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: d6c83fd0d352ad8dfe4f1803c2e43ee07c012291559addd69cd55048a1beebaf
---

# Enphase Energy, Inc. (ENPH)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 51.93 / 75.96 |
| Market Cap | $2.87B (Sweet Spot $2B-$80B: Yes) |
| Price | 21.69 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.730 / 0.241 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7511 / 0.7407 / 1.014 |
| Primary 0.45d Spread / OI / DTE | 198.84% / 0 / 50 |
| 25d Skew Norm / 5d Delta | -0.0708 / N/A |
| 25d Call Wing (Spread / OI) | 198.37% / 0.0 |
| 25d Put Wing (Spread / OI) | 198.60% / 0.0 |
| Risk Note |  | convexity_gate: spread 198.8%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (0.33%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[BE]], [[SEDG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -12.74 | 41.32% | 3.59 | 0.6456 | 9.55% | 0.3312 | 0.097 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.46 sat 71% above ENPH's price of $22.42 when this signal was computed (25 analysts)
- **[medium] `sentiment_price_divergence`:** ENPH sentiment reads bullish (0.60) while the share price fell 0.8% on Dec 2
- **[medium] `options_skew_extreme`:** ENPH 25-delta skew steepened to the 97th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
