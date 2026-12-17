---
ticker: CCI
name: "Crown Castle Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -55.1
quant_composite_score: 22.45
market_cap: 36425444590.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -11.71
s5_sv_pct: 56.84
s5_dtc: 2.86
s5_pc_vol: 0.718
s5_em_5d_pct: 4.26
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: 76020cda3e5697ed59c31c6f95b6ef24ba5dbeb0414271d61f46d861c307c9eb
---

# Crown Castle Inc. (CCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -55.10 / 22.45 |
| Market Cap | $36.43B (Sweet Spot $2B-$80B: Yes) |
| Price | 85.61 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.154 / 0.680 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2946 / 0.2375 / 1.240 |
| Primary 0.45d Spread / OI / DTE | 16.87% / 3505 / 29 |
| 25d Skew Norm / 5d Delta | 0.0733 / -0.0781 |
| 25d Call Wing (Spread / OI) | 29.79% / 407.0 |
| 25d Put Wing (Spread / OI) | 48.65% / 1257.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 48, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (11.86%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[AMT]], [[SBAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -11.71 | 56.84% | 2.86 | 0.7176 | 4.26% | None | 0.0 |

### PRO Anomalies
- **[medium] `options_oi_wall_concentration`:** CCI has a large call open-interest wall at the $85 strike for 2027-01-15: 15,542 contracts, 34% of all call open interest. Large walls often act as reference levels into expiry.
- **[medium] `price_sentiment_divergence`:** CCI price up 2.2% with significantly lower volume (0 vs 2.89M average, 0.0x), weak move that may not be sustainable
- **[medium] `options_skew_extreme`:** CCI 25-delta skew flattened to the 4th percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
<!-- STAGE5_END -->
