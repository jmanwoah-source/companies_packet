---
ticker: ITRI
name: "Itron, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -28.22
quant_composite_score: 35.89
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
s5_sv_pct: 62.95
s5_dtc: 11.5
s5_pc_vol: null
s5_em_5d_pct: 5.36
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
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
wiki_state_hash: 6637f34df04d714c541371d3ab4c9cd8b1a1fcd7af05170741e45e55ca728113
---

# Itron, Inc. (ITRI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -28.22 / 35.89 |
| Market Cap | $4.40B (Sweet Spot $2B-$80B: Yes) |
| Price | 100.24 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.390 / 0.636 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3271 / 0.3121 / 1.048 |
| Primary 0.45d Spread / OI / DTE | 107.69% / 2 / 52 |
| 25d Skew Norm / 5d Delta | 0.1198 / 0.1437 |
| 25d Call Wing (Spread / OI) | 114.89% / 33.0 |
| 25d Put Wing (Spread / OI) | 101.30% / 30.0 |
| Risk Note |  | convexity_gate: spread 107.7%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.49%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 20.05 | 62.95% | 11.5 | None | 5.36% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $129.67 was 29% above ITRI's recorded price of $100.33 (9 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ITRI surged to 54% of volume, well above its 20-day avg of 23%
- **[medium] `volume_drop_anomaly`:** ITRI shows unusual volume drop: 180.82K vs 495.68K average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
