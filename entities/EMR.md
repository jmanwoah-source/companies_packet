---
ticker: EMR
name: "Emerson Electric Co."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 9.2
quant_composite_score: 54.6
market_cap: 90184354000.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -10.67
s5_sv_pct: 59.58
s5_dtc: 3.2
s5_pc_vol: 0.185
s5_em_5d_pct: 3.92
s5_div: -0.169
s5_wc_mat: 0.123
s5_updated: "2026-12-31"
tags:
- pillar/energy_materials
- etf/grid
- etf/robo
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: f0e924c5746fe72657556d05f1e4eb2e4efbb8d66631fe1b7582ed780be81aaa
---

# Emerson Electric Co. (EMR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 9.20 / 54.60 |
| Market Cap | $90.18B (Sweet Spot $2B-$80B: No) |
| Price | 164.39 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.572 / 0.493 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3074 / 0.3210 / 0.958 |
| Primary 0.45d Spread / OI / DTE | 56.31% / 5 / 50 |
| 25d Skew Norm / 5d Delta | 0.1757 / N/A |
| 25d Call Wing (Spread / OI) | 17.65% / 246.0 |
| 25d Put Wing (Spread / OI) | 15.00% / 27.0 |
| Risk Note |  | convexity_gate: spread 56.3%; OI 5 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 33, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: ROBO (1.42%), GRID (0.43%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ETN]], [[HON]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -10.67 | 59.58% | 3.2 | 0.1846 | 3.92% | -0.1693 | 0.123 |

### PRO Anomalies
- **[medium] `volume_drop_anomaly`:** EMR shows unusual volume drop: 1.19M vs 2.78M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `volume_drop_anomaly`:** EMR shows unusual volume drop: 1.22M vs 2.99M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `volume_drop_anomaly`:** EMR shows unusual volume drop: 1.20M vs 3.12M average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
