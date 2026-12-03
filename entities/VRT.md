---
ticker: VRT
name: "Vertiv Holdings Co"
pillar: ENERGY_MATERIALS
tier: EMERGING_EDGE
net_score: 49.98
quant_composite_score: 74.99
market_cap: 68814072600.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 20.58
s5_sv_pct: 46.06
s5_dtc: 1.44
s5_pc_vol: 1.181
s5_em_5d_pct: 8.94
s5_div: -0.075
s5_wc_mat: 0.0
s5_updated: "2026-12-03"
tags:
- pillar/energy_materials
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: d8c99c9f9e1d35b2f03b733d20ba0017120f465e63d81106bab747ad14188dfc
---

# Vertiv Holdings Co (VRT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 49.98 / 74.99 |
| Market Cap | $68.81B (Sweet Spot $2B-$80B: Yes) |
| Price | 178.71 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.819 / 0.352 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6162 / 1.1670 / 0.528 |
| Primary 0.45d Spread / OI / DTE | 28.14% / 0 / 50 |
| 25d Skew Norm / 5d Delta | 0.0527 / -0.1237 |
| 25d Call Wing (Spread / OI) | 60.80% / 0.0 |
| 25d Put Wing (Spread / OI) | 49.51% / 0.0 |
| Risk Note |  | convexity_gate: spread 28.1%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ETN]], [[FPS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 20.58 | 46.06% | 1.44 | 1.1806 | 8.94% | -0.0746 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $324.85 sat 60% above VRT's price of $202.97 when this signal was computed (30 analysts)
- **[medium] `options_skew_extreme`:** VRT 25-delta skew steepened to the 95th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[high] `sentiment_3std_deviation`:** VRT Sentiment is significantly below, 4.6 standard deviations below baseline (current: -0.67, baseline: 0.31)
<!-- STAGE5_END -->
