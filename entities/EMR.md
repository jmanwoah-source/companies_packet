---
ticker: EMR
name: "Emerson Electric Co."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 19.23
quant_composite_score: 59.61
market_cap: 90184354000.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -26.4
s5_sv_pct: 63.33
s5_dtc: 3.2
s5_pc_vol: 0.24
s5_em_5d_pct: 3.92
s5_div: -0.222
s5_wc_mat: 0.123
s5_updated: "2026-12-30"
tags:
- pillar/energy_materials
- etf/grid
- etf/robo
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: 73a19c23a5a21ace8db6239105d46757035768ba578707beea0d81d5e27ef98f
---

# Emerson Electric Co. (EMR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 19.23 / 59.61 |
| Market Cap | $90.18B (Sweet Spot $2B-$80B: No) |
| Price | 164.39 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.706 / 0.541 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3229 / 0.3589 / 0.900 |
| Primary 0.45d Spread / OI / DTE | 14.08% / 2 / 51 |
| 25d Skew Norm / 5d Delta | 0.1409 / -0.0392 |
| 25d Call Wing (Spread / OI) | 27.91% / 144.0 |
| 25d Put Wing (Spread / OI) | 24.00% / 27.0 |
| Risk Note |  | convexity_gate: OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 34, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: ROBO (1.42%), GRID (0.43%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ETN]], [[HON]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -26.4 | 63.33% | 3.2 | 0.2398 | 3.92% | -0.2218 | 0.123 |

### PRO Anomalies
- **[medium] `volume_drop_anomaly`:** EMR shows unusual volume drop: 1.22M vs 2.99M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `volume_drop_anomaly`:** EMR shows unusual volume drop: 1.20M vs 3.12M average (0.4x normal), indicating decreased interest or consolidation phase
- **[high] `volume_drop_anomaly`:** EMR shows unusual volume drop: 795.39K vs 3.23M average (0.2x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
