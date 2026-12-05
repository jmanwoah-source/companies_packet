---
ticker: ENPH
name: "Enphase Energy, Inc."
pillar: ENERGY_MATERIALS
tier: EMERGING_EDGE
net_score: 75.55
quant_composite_score: 87.78
market_cap: 2895030320.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 8.03
s5_sv_pct: 30.86
s5_dtc: 3.59
s5_pc_vol: 3.32
s5_em_5d_pct: 9.49
s5_div: 0.139
s5_wc_mat: 0.097
s5_updated: "2026-12-04"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 21c327c4054b759cc0063e973b9bda722088807d6c6ae9f0d3227d0f2fe7dbd2
---

# Enphase Energy, Inc. (ENPH)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 75.55 / 87.78 |
| Market Cap | $2.90B (Sweet Spot $2B-$80B: Yes) |
| Price | 21.88 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.080 / 0.242 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6407 / 0.7271 / 0.881 |
| Primary 0.45d Spread / OI / DTE | 109.20% / 0 / 49 |
| 25d Skew Norm / 5d Delta | 0.3053 / N/A |
| 25d Call Wing (Spread / OI) | 197.22% / 0.0 |
| 25d Put Wing (Spread / OI) | 185.61% / 0.0 |
| Risk Note |  | convexity_gate: spread 109.2%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 59, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.32%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[BE]], [[SEDG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.03 | 30.86% | 3.59 | 3.3197 | 9.49% | 0.1391 | 0.097 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SEDG]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.46 was 68% above ENPH's $22.80 price on Dec 4 (25 analysts)
- **[high] `options_pc_ratio_extreme`:** ENPH put/call volume ratio reached the 100th percentile of its 1-year range (3.32): put activity is unusually heavy relative to this stock's own history.
- **[medium] `options_skew_extreme`:** ENPH 25-delta skew steepened to the 95th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
