---
ticker: ETN
name: "Eaton Corporation plc"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -37.29
quant_composite_score: 31.36
market_cap: 133170030000.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.83
s5_sv_pct: 46.62
s5_dtc: 2.31
s5_pc_vol: 0.596
s5_em_5d_pct: 5.98
s5_div: 0.101
s5_wc_mat: 0.0
s5_updated: "2026-12-04"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 7667a160eefd36ce233bc2ecd09c56ece9f6279747aed9f7a87a4fef206718ff
---

# Eaton Corporation plc (ETN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -37.29 / 31.36 |
| Market Cap | $133.17B (Sweet Spot $2B-$80B: No) |
| Price | 342.78 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.443 / 0.776 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4291 / 0.6422 / 0.668 |
| Primary 0.45d Spread / OI / DTE | 22.09% / 0 / 49 |
| 25d Skew Norm / 5d Delta | 0.0590 / -0.0801 |
| 25d Call Wing (Spread / OI) | 38.89% / 0.0 |
| 25d Put Wing (Spread / OI) | 40.00% / 0.0 |
| Risk Note |  | convexity_gate: spread 22.1%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 59, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (7.63%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[EMR]], [[HUBB]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.83 | 46.62% | 2.31 | 0.5957 | 5.98% | 0.1005 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[GNRC]], [[VRT]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $461.30 was 29% above ETN's $356.01 price on Dec 4 (27 analysts)
- **[medium] `insider_buy_signal`:** 4 insiders at Eaton Corp plc (ETN) bought shares in the past 30 days: 5 trades totaling $820K
- **[medium] `options_skew_extreme`:** ETN 25-delta skew steepened to the 97th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
