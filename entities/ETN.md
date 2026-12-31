---
ticker: ETN
name: "Eaton Corporation plc"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -60.05
quant_composite_score: 19.98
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
s5_d30: -26.25
s5_sv_pct: 38.03
s5_dtc: 3.15
s5_pc_vol: 0.72
s5_em_5d_pct: 5.43
s5_div: 0.112
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: ec4d02bb692c788f53141d1437f0232fe54921ee0a56ff2c38fb9977b370492e
---

# Eaton Corporation plc (ETN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -60.05 / 19.98 |
| Market Cap | $130.26B (Sweet Spot $2B-$80B: No) |
| Price | 335.28 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.250 / 0.840 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4332 / 0.4036 / 1.073 |
| Primary 0.45d Spread / OI / DTE | 17.57% / 95 / 50 |
| 25d Skew Norm / 5d Delta | 0.0815 / N/A |
| 25d Call Wing (Spread / OI) | 19.05% / 79.0 |
| 25d Put Wing (Spread / OI) | 32.00% / 6.0 |
| Risk Note |  | convexity_gate: OI 95 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 33, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: GRID (7.86%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[EMR]], [[HUBB]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -26.25 | 38.03% | 3.15 | 0.7195 | 5.43% | 0.1123 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[GNRC]], [[VRT]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $436.46 was 31% above ETN's recorded price of $331.14 (26 analysts)
- **[medium] `politician_sell_cluster`:** 3 members of Congress disclosed sales of $ETN in the past 30 days (1 Dem, 2 Reps); trades dated 2024-09-17 to 2026-12-15
- **[high] `volume_drop_anomaly`:** ETN shows unusual volume drop: 596.07K vs 2.78M average (0.2x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
