---
ticker: IOT
name: "Samsara Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 41.26
quant_composite_score: 70.63
market_cap: 25497489063.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 8.33
s5_sv_pct: 46.72
s5_dtc: 8.21
s5_pc_vol: 0.301
s5_em_5d_pct: 7.01
s5_div: 0.024
s5_wc_mat: 0.794
s5_updated: "2026-12-18"
tags:
- pillar/ai_infra
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
wiki_state_hash: 45be998a45f16ba3901d9f8dec056c4a3c3c6d1806455f54110e4ab59a7e45e8
---

# Samsara Inc. (IOT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 41.26 / 70.63 |
| Market Cap | $25.50B (Sweet Spot $2B-$80B: Yes) |
| Price | 43.40 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.538 / 0.165 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.4834 / 0.3873 / 1.248 |
| Primary 0.45d Spread / OI / DTE | 56.31% / 580 / 60 |
| 25d Skew Norm / 5d Delta | 0.1111 / 0.1146 |
| 25d Call Wing (Spread / OI) | 64.00% / 1721.0 |
| 25d Put Wing (Spread / OI) | 42.62% / 84.0 |
| Risk Note |  | convexity_gate: spread 56.3% |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-03 (days: -18, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.60%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.33 | 46.72% | 8.21 | 0.3012 | 7.01% | 0.0235 | 0.794 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** IOT sentiment reads bearish (-0.27) while the share price rose 5.8% on Dec 17
- **[medium] `options_oi_wall_concentration`:** IOT has a large call open-interest wall at the $45 strike for 2027-01-15: 15,236 contracts, 15% of all call open interest. Large walls often act as reference levels into expiry.
- **[medium] `price_sentiment_divergence`:** IOT price up 5.8% with lower than average volume (3.91M vs 5.30M average, 0.7x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-12-08, mat=0.794)
- [MODIFIED] Our business, operations, and financial condition are subject to various risks and uncertainties that could materially adversely affect our business, results of operations, financial condition, growth
<!-- STAGE5_END -->
