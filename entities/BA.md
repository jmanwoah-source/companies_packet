---
ticker: BA
name: "The Boeing Company"
pillar: DEFENSE
tier: NEUTRAL
net_score: -72.46
quant_composite_score: 13.77
market_cap: 126688971908.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 25.54
s5_sv_pct: 41.24
s5_dtc: 2.82
s5_pc_vol: 1.038
s5_em_5d_pct: 5.02
s5_div: -0.076
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/defense
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: e29de7e30214730de1ebeceb0b06b76cca38fa1b1f40b8e4ebd7412720f18fb3
---

# The Boeing Company (BA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -72.46 / 13.77 |
| Market Cap | $126.69B (Sweet Spot $2B-$80B: No) |
| Price | 159.87 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.041 / 0.821 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.4102 / 0.3453 / 1.188 |
| Primary 0.45d Spread / OI / DTE | 16.39% / 67 / 43 |
| 25d Skew Norm / 5d Delta | 0.1043 / -0.0027 |
| 25d Call Wing (Spread / OI) | 41.76% / 43.0 |
| 25d Put Wing (Spread / OI) | 20.18% / 30.0 |
| Risk Note |  | convexity_gate: OI 67 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 40, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 25.54 | 41.24% | 2.82 | 1.0379 | 5.02% | -0.0763 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $232.70 was 54% above BA's recorded price of $150.52 (27 analysts)
- **[medium] `options_pc_ratio_extreme`:** BA put/call volume ratio reached the 98th percentile of its 1-year range (3.43): put activity is unusually heavy relative to this stock's own history.
- **[medium] `mention_anomaly`:** BA experiencing significant mention volume spike: 231 mentions (3.9σ above its recent baseline)
<!-- STAGE5_END -->
