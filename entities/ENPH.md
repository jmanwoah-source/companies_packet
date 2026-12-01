---
ticker: ENPH
name: "Enphase Energy, Inc."
pillar: ENERGY_MATERIALS
tier: EMERGING_EDGE
net_score: 57.42
quant_composite_score: 78.71
market_cap: 2869890660.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -6.96
s5_sv_pct: 30.47
s5_dtc: 3.59
s5_pc_vol: 1.185
s5_em_5d_pct: 9.97
s5_div: 0.298
s5_wc_mat: 0.097
s5_updated: "2026-12-01"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: ce2f8be1ecf25352586628efd01678294e90e36ca46f9588ff8248073a7fdcd1
---

# Enphase Energy, Inc. (ENPH)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 57.42 / 78.71 |
| Market Cap | $2.87B (Sweet Spot $2B-$80B: Yes) |
| Price | 21.69 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.833 / 0.277 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6702 / 0.8796 / 0.762 |
| Primary 0.45d Spread / OI / DTE | 31.50% / 1954 / 45 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 33.66% / 1873.0 |
| Risk Note |  | convexity_gate: spread 31.5% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (0.33%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[BE]], [[SEDG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -6.96 | 30.47% | 3.59 | 1.1854 | 9.97% | 0.2983 | 0.097 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[BE]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.46 sits 75% above current price $21.89 for ENPH (25 analysts)
- **[medium] `options_skew_extreme`:** ENPH 25-delta skew steepened to the 96th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `analyst_called_it`:** ENPH fell 24.7% over the 5 sessions to Nov 20. Jefferies cut its price target to $42 on Sep 21, 53 days before the move began. Of the 14 firms that published a price target on ENPH in the 90 days before the move, 13 had revised downward, 1 had revised upward and 0 left targets unchanged.
<!-- STAGE5_END -->
