---
ticker: IOT
name: "Samsara Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 41.26
quant_composite_score: 70.63
market_cap: 25344740380.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 75.51
s5_dtc: 4.98
s5_pc_vol: 0.214
s5_em_5d_pct: 6.46
s5_div: -0.121
s5_wc_mat: 0.794
s5_updated: "2026-12-28"
tags:
- pillar/ai_infra
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
wiki_state_hash: a98ba4560234e9c924ffcaf109648cdc4c4387eab216190121e450ab1acc227c
---

# Samsara Inc. (IOT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 41.26 / 70.63 |
| Market Cap | $25.34B (Sweet Spot $2B-$80B: Yes) |
| Price | 43.14 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.538 / 0.165 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.4753 / 0.3606 / 1.318 |
| Primary 0.45d Spread / OI / DTE | 28.00% / 652 / 53 |
| 25d Skew Norm / 5d Delta | 0.1020 / 0.0421 |
| 25d Call Wing (Spread / OI) | 15.38% / 1330.0 |
| 25d Put Wing (Spread / OI) | 19.61% / 75.0 |
| Risk Note |  | convexity_gate: spread 28.0% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: ROBO (1.29%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 75.51% | 4.98 | 0.2145 | 6.46% | -0.1206 | 0.794 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on IOT surged to 43% of volume, well above its 20-day avg of 19%
- **[medium] `options_oi_wall_concentration`:** IOT has a large call open-interest wall at the $45 strike for 2027-01-15: 15,840 contracts, 19% of all call open interest. Large walls often act as reference levels into expiry.
- **[medium] `volume_drop_anomaly`:** IOT shows unusual volume drop: 1.75M vs 4.85M average (0.4x normal), indicating decreased interest or consolidation phase

### SEC Item 1A Risk Diff (10-Q 2026-12-08, mat=0.794)
- [MODIFIED] Our business, operations, and financial condition are subject to various risks and uncertainties that could materially adversely affect our business, results of operations, financial condition, growth
<!-- STAGE5_END -->
