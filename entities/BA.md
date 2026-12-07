---
ticker: BA
name: "The Boeing Company"
pillar: DEFENSE
tier: NEUTRAL
net_score: -53.23
quant_composite_score: 23.38
market_cap: 134312340331.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -36.61
s5_sv_pct: 36.38
s5_dtc: 2.22
s5_pc_vol: 1.86
s5_em_5d_pct: 4.68
s5_div: 0.259
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/defense
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
wiki_state_hash: 8328bfe9718fd247d4331b1f7580b12a1be025dc3d148ae03536a11b102cbd2a
---

# The Boeing Company (BA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -53.23 / 23.38 |
| Market Cap | $134.31B (Sweet Spot $2B-$80B: No) |
| Price | 169.49 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.259 / 0.763 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3351 / 0.2915 / 1.149 |
| Primary 0.45d Spread / OI / DTE | 14.11% / 9 / 46 |
| 25d Skew Norm / 5d Delta | 0.1337 / -0.0729 |
| 25d Call Wing (Spread / OI) | 25.35% / 77.0 |
| 25d Put Wing (Spread / OI) | 20.86% / 3.0 |
| Risk Note |  | convexity_gate: OI 9 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -36.61 | 36.38% | 2.22 | 1.8602 | 4.68% | 0.2591 | 0.0 |

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** BA put/call volume ratio reached the 97th percentile of its 1-year range (1.86): put activity is unusually heavy relative to this stock's own history.
- **[medium] `analyst_target_divergence`:** Analyst mean target $233.04 was 37% above BA's recorded price of $169.49 (27 analysts)
- **[medium] `options_pc_ratio_extreme`:** BA put/call volume ratio reached the 97th percentile of its 1-year range (1.86): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
