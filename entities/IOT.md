---
ticker: IOT
name: "Samsara Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 40.06
quant_composite_score: 70.03
market_cap: 23921971521.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -42.21
s5_sv_pct: 53.41
s5_dtc: 8.21
s5_pc_vol: 0.766
s5_em_5d_pct: 7.91
s5_div: 0.175
s5_wc_mat: 0.794
s5_updated: "2026-12-17"
tags:
- pillar/ai_infra
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
wiki_state_hash: a5204aa1bf208ad12ce2050dd8808e08e1b3d33f22bb268e12487880a1859598
---

# Samsara Inc. (IOT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 40.06 / 70.03 |
| Market Cap | $23.92B (Sweet Spot $2B-$80B: Yes) |
| Price | 40.85 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.497 / 0.136 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.4924 / 0.3707 / 1.328 |
| Primary 0.45d Spread / OI / DTE | 36.14% / 0 / 43 |
| 25d Skew Norm / 5d Delta | 0.1158 / -0.0169 |
| 25d Call Wing (Spread / OI) | 90.00% / 0.0 |
| 25d Put Wing (Spread / OI) | 30.51% / 0.0 |
| Risk Note |  | convexity_gate: spread 36.1%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-03 (days: -14, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: ROBO (1.59%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -42.21 | 53.41% | 8.21 | 0.766 | 7.91% | 0.175 | 0.794 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $52.34 was 29% above IOT's recorded price of $40.48 (25 analysts)
- **[medium] `sentiment_price_divergence`:** IOT sentiment reads bullish (0.80) while the share price fell 2.3% on Dec 16
- **[medium] `options_oi_wall_concentration`:** IOT has a large call open-interest wall at the $45 strike for 2027-01-15: 15,243 contracts, 15% of all call open interest. Large walls often act as reference levels into expiry.

### SEC Item 1A Risk Diff (10-Q 2026-12-08, mat=0.794)
- [MODIFIED] Our business, operations, and financial condition are subject to various risks and uncertainties that could materially adversely affect our business, results of operations, financial condition, growth
<!-- STAGE5_END -->
