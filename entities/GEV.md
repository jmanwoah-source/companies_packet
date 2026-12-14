---
ticker: GEV
name: "GE Vernova Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -17.6
quant_composite_score: 41.2
market_cap: 181285262815.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 21.25
s5_sv_pct: 39.63
s5_dtc: 2.61
s5_pc_vol: 0.463
s5_em_5d_pct: 7.97
s5_div: 0.076
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/tight
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: e2c6b394f98ed5eee49d3866a4f93caba6f64d3d6d4ac2ea084679573681317f
---

# GE Vernova Inc. (GEV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -17.60 / 41.20 |
| Market Cap | $181.29B (Sweet Spot $2B-$80B: No) |
| Price | 684.93 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / THIN_SHORT_WING |
| Bull / Bear Edge | 0.518 / 0.670 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5761 / 0.7092 / 0.812 |
| Primary 0.45d Spread / OI / DTE | 7.03% / 5950 / 32 |
| 25d Skew Norm / 5d Delta | 0.0875 / -0.0307 |
| 25d Call Wing (Spread / OI) | 28.01% / 661.0 |
| 25d Put Wing (Spread / OI) | 29.91% / 363.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 44, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.87%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 21.25 | 39.63% | 2.61 | 0.4629 | 7.97% | 0.0761 | 0.0 |

### PRO Anomalies
- **[high] `options_pc_ratio_extreme`:** GEV put/call volume ratio fell to the 1st percentile of its 1-year range (0.46): call activity is unusually dominant relative to this stock's own history.
- **[medium] `analyst_target_divergence`:** Analyst mean target $1121.49 was 63% above GEV's recorded price of $684.93 (33 analysts)
- **[high] `options_pc_ratio_extreme`:** GEV put/call volume ratio fell to the 1st percentile of its 1-year range (0.46): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
