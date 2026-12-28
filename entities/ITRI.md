---
ticker: ITRI
name: "Itron, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -17.5
quant_composite_score: 41.25
market_cap: 4396566496.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 20.05
s5_sv_pct: 83.08
s5_dtc: 11.5
s5_pc_vol: 0.0
s5_em_5d_pct: 4.26
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-28"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 0198df30f4216d57d0e1d22f83b8435271e4c2899e517e77de645cce0254b7c3
---

# Itron, Inc. (ITRI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -17.50 / 41.25 |
| Market Cap | $4.40B (Sweet Spot $2B-$80B: Yes) |
| Price | 100.24 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.432 / 0.582 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3343 / 0.3232 / 1.034 |
| Primary 0.45d Spread / OI / DTE | 91.97% / 2 / 53 |
| 25d Skew Norm / 5d Delta | 0.1355 / -0.0424 |
| 25d Call Wing (Spread / OI) | 113.04% / 33.0 |
| 25d Put Wing (Spread / OI) | 153.25% / 30.0 |
| Risk Note |  | convexity_gate: spread 92.0%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.49%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 20.05 | 83.08% | 11.5 | 0.0 | 4.26% | None | 0.0 |

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** ITRI put/call volume ratio fell to the 3rd percentile of its 1-year range (0.00): call activity is unusually dominant relative to this stock's own history.
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ITRI surged to 54% of volume, well above its 20-day avg of 23%
- **[medium] `analyst_target_divergence`:** Analyst mean target $129.67 was 29% above ITRI's recorded price of $100.24 (9 analysts)
<!-- STAGE5_END -->
