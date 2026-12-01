---
ticker: ETN
name: "Eaton Corporation plc"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -56.19
quant_composite_score: 21.91
market_cap: 126619920000.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.68
s5_sv_pct: 24.78
s5_dtc: 2.31
s5_pc_vol: 1.71
s5_em_5d_pct: 6.12
s5_div: 0.028
s5_wc_mat: 0.0
s5_updated: "2026-12-01"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: d583487f7efd783f1dc1a35a3a37800c68bb0047cd1a9514c14c0e00c081cce9
---

# Eaton Corporation plc (ETN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -56.19 / 21.91 |
| Market Cap | $126.62B (Sweet Spot $2B-$80B: No) |
| Price | 325.92 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.315 / 0.855 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4135 / 0.7471 / 0.553 |
| Primary 0.45d Spread / OI / DTE | 5.88% / 464 / 45 |
| 25d Skew Norm / 5d Delta | 0.0692 / N/A |
| 25d Call Wing (Spread / OI) | 17.39% / 304.0 |
| 25d Put Wing (Spread / OI) | 8.37% / 332.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (7.52%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[EMR]], [[HUBB]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.68 | 24.78% | 2.31 | 1.7096 | 6.12% | 0.0279 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[PWR]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $465.67 sits 40% above current price $330.46 for ETN (27 analysts)
- **[medium] `insider_buy_signal`:** 4 insiders at Eaton Corp plc (ETN) bought shares in the past 30 days: 5 trades totaling $820K
- **[medium] `options_skew_extreme`:** ETN 25-delta skew steepened to the 97th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
