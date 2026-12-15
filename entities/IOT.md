---
ticker: IOT
name: "Samsara Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 51.24
quant_composite_score: 75.62
market_cap: 23921971521.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 21.42
s5_sv_pct: 49.89
s5_dtc: 8.21
s5_pc_vol: 0.476
s5_em_5d_pct: 8.25
s5_div: 0.268
s5_wc_mat: 0.794
s5_updated: "2026-12-15"
tags:
- pillar/ai_infra
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
wiki_state_hash: 7bd90195da6fd956bd9877b143e2474d6eb25df68b76177ccfbbe7efa9a7b626
---

# Samsara Inc. (IOT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 51.24 / 75.62 |
| Market Cap | $23.92B (Sweet Spot $2B-$80B: Yes) |
| Price | 40.85 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.645 / 0.164 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.4665 / 0.3855 / 1.210 |
| Primary 0.45d Spread / OI / DTE | 54.55% / 1277 / 31 |
| 25d Skew Norm / 5d Delta | 0.0566 / 0.0652 |
| 25d Call Wing (Spread / OI) | 133.33% / 1035.0 |
| 25d Put Wing (Spread / OI) | 69.39% / 599.0 |
| Risk Note |  | convexity_gate: spread 54.5% |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-03 (days: -12, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: ROBO (1.59%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 21.42 | 49.89% | 8.21 | 0.4757 | 8.25% | 0.2683 | 0.794 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $52.34 was 28% above IOT's recorded price of $40.67 (25 analysts)
- **[medium] `options_oi_wall_concentration`:** IOT has a large call open-interest wall at the $45 strike for 2027-01-15: 15,004 contracts, 15% of all call open interest. Large walls often act as reference levels into expiry.
- **[high] `sec_filing_risk_change`:** IOT heavily rewrote the Risk Factors section in its new 10-Q (filed 2026-12-08) vs the prior 10-Q; change score 0.79 on a 0 to 1 scale

### SEC Item 1A Risk Diff (10-Q 2026-12-08, mat=0.794)
- [MODIFIED] Our business, operations, and financial condition are subject to various risks and uncertainties that could materially adversely affect our business, results of operations, financial condition, growth
<!-- STAGE5_END -->
