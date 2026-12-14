---
ticker: IOT
name: "Samsara Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 53.01
quant_composite_score: 76.5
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
s5_d30: -4.01
s5_sv_pct: 57.66
s5_dtc: 8.21
s5_pc_vol: 0.42
s5_em_5d_pct: 7.97
s5_div: 0.146
s5_wc_mat: 0.794
s5_updated: "2026-12-14"
tags:
- pillar/ai_infra
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
wiki_state_hash: d67716846d24ec7150844fc98d6688d725a4a3c97ab8ebabd47e0f43f46d5498
---

# Samsara Inc. (IOT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 53.01 / 76.50 |
| Market Cap | $23.92B (Sweet Spot $2B-$80B: Yes) |
| Price | 40.85 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.631 / 0.129 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.6398 / 0.3852 / 1.661 |
| Primary 0.45d Spread / OI / DTE | 66.67% / 182 / 32 |
| 25d Skew Norm / 5d Delta | 0.0169 / -0.0363 |
| 25d Call Wing (Spread / OI) | 97.14% / 1104.0 |
| 25d Put Wing (Spread / OI) | 63.41% / 191.0 |
| Risk Note |  | convexity_gate: spread 66.7% |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-03 (days: -11, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: ROBO (1.59%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 57.66% | 8.21 | 0.4197 | 7.97% | 0.1459 | 0.794 |

### PRO Anomalies
- **[high] `sec_filing_risk_change`:** IOT heavily rewrote the Risk Factors section in its new 10-Q (filed 2026-12-08) vs the prior 10-Q; change score 0.79 on a 0 to 1 scale
- **[medium] `analyst_target_divergence`:** Analyst mean target $52.13 was 27% above IOT's recorded price of $40.85 (24 analysts)
- **[medium] `sentiment_price_divergence`:** IOT sentiment reads bullish (1.00) while the share price fell 2.1% on Dec 10

### SEC Item 1A Risk Diff (10-Q 2026-12-08, mat=0.794)
- [MODIFIED] Our business, operations, and financial condition are subject to various risks and uncertainties that could materially adversely affect our business, results of operations, financial condition, growth
<!-- STAGE5_END -->
