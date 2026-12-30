---
ticker: ETN
name: "Eaton Corporation plc"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -64.11
quant_composite_score: 17.94
market_cap: 130256280000.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -28.26
s5_sv_pct: 38.94
s5_dtc: 3.15
s5_pc_vol: 0.811
s5_em_5d_pct: 5.16
s5_div: -0.002
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: 4ec0af00a63de616444598d4f76e8b16cb99c3b66bd410117402f727b7dfa5d4
---

# Eaton Corporation plc (ETN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -64.11 / 17.94 |
| Market Cap | $130.26B (Sweet Spot $2B-$80B: No) |
| Price | 335.28 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.227 / 0.873 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4387 / 0.4632 / 0.947 |
| Primary 0.45d Spread / OI / DTE | 18.48% / 26 / 51 |
| 25d Skew Norm / 5d Delta | 0.0698 / 0.0145 |
| 25d Call Wing (Spread / OI) | 37.97% / 79.0 |
| 25d Put Wing (Spread / OI) | 36.69% / 160.0 |
| Risk Note |  | convexity_gate: OI 26 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 34, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: GRID (7.86%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[EMR]], [[HUBB]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -28.26 | 38.94% | 3.15 | 0.8107 | 5.16% | -0.0024 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $436.46 was 31% above ETN's recorded price of $333.16 (26 analysts)
- **[medium] `politician_sell_cluster`:** 3 members of Congress disclosed sales of $ETN in the past 30 days (1 Dem, 2 Reps); trades dated 2024-09-17 to 2026-12-15
- **[high] `volume_drop_anomaly`:** ETN shows unusual volume drop: 596.07K vs 2.78M average (0.2x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
