---
ticker: JOBY
name: "Joby Aviation, Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 20.13
quant_composite_score: 60.07
market_cap: 3802233600.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.63
s5_sv_pct: 41.02
s5_dtc: 5.81
s5_pc_vol: 0.756
s5_em_5d_pct: 11.13
s5_div: 0.394
s5_wc_mat: 0.769
s5_updated: "2026-12-07"
tags:
- pillar/physical_ai_robotics
- etf/jedi
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 50cea110c1c92870d120db9b5fc1eed71076f626f72c8650dee698dd89e729a9
---

# Joby Aviation, Inc. (JOBY)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 20.13 / 60.07 |
| Market Cap | $3.80B (Sweet Spot $2B-$80B: Yes) |
| Price | 3.74 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.609 / 0.435 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.8201 / 0.8966 / 0.915 |
| Primary 0.45d Spread / OI / DTE | 35.29% / 4462 / 39 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 70.97% / 1982.0 |
| Risk Note |  | convexity_gate: spread 35.3% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (2.84%), ROBO (0.87%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ACHR]], [[BETA]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.63 | 41.02% | 5.81 | 0.7558 | 11.13% | 0.3942 | 0.769 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** JOBY 25-delta skew flattened to the 1st percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `sentisense_score_3std_deviation`:** JOBY SentiSense Score is significantly above, 3.2 standard deviations above baseline (current: 25.35, baseline: -0.31)
- **[medium] `sentiment_price_divergence`:** JOBY sentiment reads bullish (1.00) while the share price fell 2.7% on Dec 6

### SEC Item 1A Risk Diff (10-Q 2026-11-05, mat=0.769)
- [MODIFIED] Item 1A. Risk Factors. Our business, prospects, financial condition, operating results and the price of our common stock may be affected by a number of factors, whether currently known or unknown, inc
<!-- STAGE5_END -->
