---
ticker: IOT
name: "Samsara Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 43.23
quant_composite_score: 71.61
market_cap: 25497489063.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 31.62
s5_sv_pct: 53.27
s5_dtc: 8.21
s5_pc_vol: 0.248
s5_em_5d_pct: 6.46
s5_div: 0.086
s5_wc_mat: 0.794
s5_updated: "2026-12-24"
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
wiki_state_hash: 7d9219c3eff5013b42bb0b792d973d220568a3d8b88746cd767db1f14b2c0caf
---

# Samsara Inc. (IOT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 43.23 / 71.61 |
| Market Cap | $25.50B (Sweet Spot $2B-$80B: Yes) |
| Price | 43.40 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.521 / 0.127 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.4810 / 0.3668 / 1.312 |
| Primary 0.45d Spread / OI / DTE | 24.76% / 652 / 57 |
| 25d Skew Norm / 5d Delta | 0.1395 / -0.0922 |
| 25d Call Wing (Spread / OI) | 10.53% / 2475.0 |
| 25d Put Wing (Spread / OI) | 20.00% / 75.0 |
| Risk Note |  | convexity_gate: spread 24.8% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: ROBO (1.60%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 31.62 | 53.27% | 8.21 | 0.2479 | 6.46% | 0.0862 | 0.794 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** IOT sentiment reads bullish (0.43) while the share price fell 1.2% on Dec 23
- **[medium] `options_oi_wall_concentration`:** IOT has a large call open-interest wall at the $45 strike for 2027-01-15: 15,813 contracts, 19% of all call open interest. Large walls often act as reference levels into expiry.
- **[high] `company_kpi_trend`:** IOT: GAAP Net Income (Loss) per Share, Diluted up 800.0% year over year, Q3 FY2026 to Q3 FY2027 (favorable)

### SEC Item 1A Risk Diff (10-Q 2026-12-08, mat=0.794)
- [MODIFIED] Our business, operations, and financial condition are subject to various risks and uncertainties that could materially adversely affect our business, results of operations, financial condition, growth
<!-- STAGE5_END -->
