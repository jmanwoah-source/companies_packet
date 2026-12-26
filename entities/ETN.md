---
ticker: ETN
name: "Eaton Corporation plc"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -75.24
quant_composite_score: 12.38
market_cap: 130256280000.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -15.44
s5_sv_pct: 40.34
s5_dtc: 3.15
s5_pc_vol: 1.065
s5_em_5d_pct: 4.88
s5_div: 0.006
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: a7d3837f6f77abda9e7d54fc669636c21842e4b8246226994d92e5d3e527b421
---

# Eaton Corporation plc (ETN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -75.24 / 12.38 |
| Market Cap | $130.26B (Sweet Spot $2B-$80B: No) |
| Price | 335.28 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.185 / 1.017 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4212 / 0.4722 / 0.892 |
| Primary 0.45d Spread / OI / DTE | 12.69% / 50 / 57 |
| 25d Skew Norm / 5d Delta | 0.0553 / -0.0163 |
| 25d Call Wing (Spread / OI) | 11.27% / 88.0 |
| 25d Put Wing (Spread / OI) | 35.29% / 61.0 |
| Risk Note |  | convexity_gate: OI 50 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 38, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (7.86%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[EMR]], [[HUBB]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -15.44 | 40.34% | 3.15 | 1.0654 | 4.88% | 0.0063 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[PWR]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $436.46 was 30% above ETN's recorded price of $335.28 (26 analysts)
- **[high] `volume_drop_anomaly`:** ETN shows unusual volume drop: 596.07K vs 2.78M average (0.2x normal), indicating decreased interest or consolidation phase
- **[medium] `politician_sell_cluster`:** 3 members of Congress disclosed sales of $ETN in the past 30 days (1 Dem, 2 Reps); trades dated 2024-09-17 to 2026-12-15
<!-- STAGE5_END -->
