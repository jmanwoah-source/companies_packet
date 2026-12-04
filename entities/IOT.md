---
ticker: IOT
name: "Samsara Inc."
pillar: AI_INFRA
tier: EMERGING_EDGE
net_score: 62.11
quant_composite_score: 81.05
market_cap: 23494481507.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 23.83
s5_sv_pct: 45.21
s5_dtc: 9.09
s5_pc_vol: 1.252
s5_em_5d_pct: 11.75
s5_div: 0.028
s5_wc_mat: null
s5_updated: "2026-12-04"
tags:
- pillar/ai_infra
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 889c03b14868e4d5d4951780dae8d62dbc7fa255a0167e6ab6ae15c7306f740e
---

# Samsara Inc. (IOT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 62.11 / 81.05 |
| Market Cap | $23.49B (Sweet Spot $2B-$80B: Yes) |
| Price | 40.12 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.777 / 0.159 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.4943 / 0.3845 / 1.285 |
| Primary 0.45d Spread / OI / DTE | 61.05% / 0 / 49 |
| 25d Skew Norm / 5d Delta | 0.2171 / 0.0786 |
| 25d Call Wing (Spread / OI) | 94.34% / 0.0 |
| 25d Put Wing (Spread / OI) | 193.85% / 0.0 |
| Risk Note |  | convexity_gate: spread 61.1%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-03 (days: -1, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: ROBO (1.56%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 23.83 | 45.21% | 9.09 | 1.2519 | 11.75% | 0.0283 | None |

### PRO Anomalies
- **[high] `mention_anomaly`:** IOT experiencing extreme mention volume spike: 50 mentions (4.2σ above its recent baseline)
- **[high] `mentions_3std_deviation`:** IOT Mentions is significantly above, 7.0 standard deviations above baseline (current: 50.00, baseline: 8.17)
- **[medium] `options_oi_wall_concentration`:** IOT has a large call open-interest wall at the $45 strike for 2027-01-15: 14,377 contracts, 15% of all call open interest. Large walls often act as reference levels into expiry.
<!-- STAGE5_END -->
