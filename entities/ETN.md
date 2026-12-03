---
ticker: ETN
name: "Eaton Corporation plc"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -51.69
quant_composite_score: 24.16
market_cap: 126619920000.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -17.88
s5_sv_pct: 35.77
s5_dtc: 2.31
s5_pc_vol: 0.739
s5_em_5d_pct: 5.85
s5_div: 0.079
s5_wc_mat: 0.0
s5_updated: "2026-12-03"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 6b6337e34858cea23968011f6f060c5aaada1804007b1220e71fa0605c4d3a80
---

# Eaton Corporation plc (ETN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -51.69 / 24.16 |
| Market Cap | $126.62B (Sweet Spot $2B-$80B: No) |
| Price | 325.92 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.369 / 0.855 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4211 / 0.7366 / 0.572 |
| Primary 0.45d Spread / OI / DTE | 20.90% / 0 / 50 |
| 25d Skew Norm / 5d Delta | 0.0508 / -0.0883 |
| 25d Call Wing (Spread / OI) | 59.15% / 0.0 |
| 25d Put Wing (Spread / OI) | 49.71% / 0.0 |
| Risk Note |  | convexity_gate: spread 20.9%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (7.52%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[EMR]], [[HUBB]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -17.88 | 35.77% | 2.31 | 0.7392 | 5.85% | 0.0791 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[VRT]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $465.67 sat 32% above ETN's price of $352.11 when this signal was computed (27 analysts)
- **[medium] `insider_buy_signal`:** 4 insiders at Eaton Corp plc (ETN) bought shares in the past 30 days: 5 trades totaling $820K
- **[medium] `options_skew_extreme`:** ETN 25-delta skew steepened to the 97th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
