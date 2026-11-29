---
ticker: AZZ
name: "AZZ Inc."
pillar: ENERGY_MATERIALS
tier: EMERGING_EDGE
net_score: 72.35
quant_composite_score: 86.17
market_cap: 3825629980.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.45
s5_sv_pct: 56.82
s5_dtc: 3.29
s5_pc_vol: null
s5_em_5d_pct: 5.71
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-11-29"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: ac0218de57ea5762ea4e08017e6b8343140a8ba5c850e93cc9387d948d20aa83
---

# AZZ Inc. (AZZ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 72.35 / 86.17 |
| Market Cap | $3.83B (Sweet Spot $2B-$80B: Yes) |
| Price | 127.85 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.878 / 0.101 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4386 / 0.5425 / 0.808 |
| Primary 0.45d Spread / OI / DTE | 51.85% / 0 / 48 |
| 25d Skew Norm / 5d Delta | 0.0264 / N/A |
| 25d Call Wing (Spread / OI) | 158.33% / 0.0 |
| 25d Put Wing (Spread / OI) | 99.24% / 0.0 |
| Risk Note |  | convexity_gate: spread 51.9%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-06 (days: 39, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.02%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.45 | 56.82% | 3.29 | None | 5.71% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $162.30 sits 26% above current price $127.85 for AZZ (10 analysts)
- **[medium] `options_skew_extreme`:** AZZ 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `volume_drop_anomaly`:** AZZ shows unusual volume drop: 93.50K vs 208.88K average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
