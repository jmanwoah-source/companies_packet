---
ticker: LRCX
name: "Lam Research Corporation"
pillar: SEMI_SUBSYSTEMS
tier: GOLDEN
net_score: 83.42
quant_composite_score: 91.71
market_cap: 240702759990.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 6.24
s5_sv_pct: 28.66
s5_dtc: 2.08
s5_pc_vol: 0.743
s5_em_5d_pct: 8.94
s5_div: -0.083
s5_wc_mat: 0.712
s5_updated: "2026-12-03"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/golden
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 1e1332705298ec33d2d3c5220685a996fe60d95a237ebb296b273899ac5678e0
---

# Lam Research Corporation (LRCX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 83.42 / 91.71 |
| Market Cap | $240.70B (Sweet Spot $2B-$80B: No) |
| Price | 192.69 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.081 / 0.059 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6196 / 1.1677 / 0.531 |
| Primary 0.45d Spread / OI / DTE | 21.11% / 0 / 50 |
| 25d Skew Norm / 5d Delta | 0.1117 / -0.0935 |
| 25d Call Wing (Spread / OI) | 49.57% / 0.0 |
| 25d Put Wing (Spread / OI) | 34.17% / 0.0 |
| Risk Note |  | convexity_gate: spread 21.1%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (3.59%), QTUM (0.87%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | No bull traps detected. Strong financials, no customer concentration data, no inventory stall, no dilution. |
| Tribunal Summary | Clean CALL setup. LRCX exhibits fortress balance sheet and strong fundamentals. No material red flags like dilution, churn, or inventory stalls. Standard semi cyclicality is the only headwind. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ACMR]], [[AMAT]], [[KLAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 6.24 | 28.66% | 2.08 | 0.7429 | 8.94% | -0.0826 | 0.712 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $360.43 sat 81% above LRCX's price of $199.11 when this signal was computed (30 analysts)
- **[medium] `sentiment_anomaly`:** LRCX showing significant sentiment anomaly: 1.00 (2.8σ above its recent baseline)
- **[medium] `sentiment_3std_deviation`:** LRCX Sentiment is significantly above, 3.2 standard deviations above baseline (current: 1.00, baseline: 0.02)

### SEC Item 1A Risk Diff (10-Q 2026-10-22, mat=0.712)
- [MODIFIED] Lam Research Corporation 2027 Q1 10-Q 24
- [MODIFIED] We face significant competition from multiple competitors, and our competitors may be able to develop products or services comparable or superior to those we offer or may adapt more quickly to new tec

### Active Narratives
- Applied Materials Rallies Ahead of Fiscal Q4 Earnings as Chip Equipment Stocks Rebound *(sent=0.5454545454545454)*
- AI Spending Fears Trigger Broad Tech Selloff, Chip Stocks Plunge and Nasdaq Posts Worst Day Since June *(sent=-0.7090909090909091)*
<!-- STAGE5_END -->
