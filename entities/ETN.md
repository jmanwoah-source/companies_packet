---
ticker: ETN
name: "Eaton Corporation plc"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -69.66
quant_composite_score: 15.17
market_cap: 130256280000.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -19.46
s5_sv_pct: 28.99
s5_dtc: 3.15
s5_pc_vol: 0.985
s5_em_5d_pct: 5.23
s5_div: 0.099
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/normal
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 1fcff725ec6d0d69b8530982c8f39c7be2c61dc9b8dc19c0c9fc3ed1b9d85546
---

# Eaton Corporation plc (ETN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -69.66 / 15.17 |
| Market Cap | $130.26B (Sweet Spot $2B-$80B: No) |
| Price | 335.28 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.273 / 1.004 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4131 / 0.4642 / 0.890 |
| Primary 0.45d Spread / OI / DTE | 9.79% / 52 / 52 |
| 25d Skew Norm / 5d Delta | 0.0537 / -0.0016 |
| 25d Call Wing (Spread / OI) | 20.61% / 77.0 |
| 25d Put Wing (Spread / OI) | 36.84% / 159.0 |
| Risk Note |  | convexity_gate: OI 52 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 35, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: GRID (7.86%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[EMR]], [[HUBB]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -19.46 | 28.99% | 3.15 | 0.9849 | 5.23% | 0.0988 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[GNRC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $436.46 was 29% above ETN's recorded price of $336.07 (26 analysts)
- **[medium] `politician_sell_cluster`:** 3 members of Congress disclosed sales of $ETN in the past 30 days (1 Dem, 2 Reps); trades dated 2024-09-17 to 2026-12-15
- **[high] `volume_drop_anomaly`:** ETN shows unusual volume drop: 596.07K vs 2.78M average (0.2x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
