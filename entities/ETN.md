---
ticker: ETN
name: "Eaton Corporation plc"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -77.37
quant_composite_score: 11.32
market_cap: 130256280000.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 1.22
s5_sv_pct: 40.34
s5_dtc: 3.15
s5_pc_vol: 1.065
s5_em_5d_pct: 4.88
s5_div: 0.095
s5_wc_mat: 0.0
s5_updated: "2026-12-28"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 62bf57d71d797c193f6fc80c98dfa86e0b1f15ea869a0205e54a92a0c152ead0
---

# Eaton Corporation plc (ETN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -77.37 / 11.32 |
| Market Cap | $130.26B (Sweet Spot $2B-$80B: No) |
| Price | 335.28 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.191 / 1.066 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4026 / 0.4718 / 0.853 |
| Primary 0.45d Spread / OI / DTE | 22.37% / 51 / 53 |
| 25d Skew Norm / 5d Delta | 0.1356 / 0.0354 |
| 25d Call Wing (Spread / OI) | 30.40% / 102.0 |
| 25d Put Wing (Spread / OI) | 30.19% / 20.0 |
| Risk Note |  | convexity_gate: spread 22.4%; OI 51 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 36, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (7.86%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[EMR]], [[HUBB]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.22 | 40.34% | 3.15 | 1.0654 | 4.88% | 0.0945 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[VRT]]

### PRO Anomalies
- **[medium] `politician_sell_cluster`:** 3 members of Congress disclosed sales of $ETN in the past 30 days (1 Dem, 2 Reps); trades dated 2024-09-17 to 2026-12-15
- **[medium] `analyst_target_divergence`:** Analyst mean target $436.46 was 30% above ETN's recorded price of $335.28 (26 analysts)
- **[high] `volume_drop_anomaly`:** ETN shows unusual volume drop: 596.07K vs 2.78M average (0.2x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
