---
ticker: LRCX
name: "Lam Research Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 73.52
quant_composite_score: 86.76
market_cap: 246311537780.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 34.6
s5_sv_pct: 27.92
s5_dtc: 2.24
s5_pc_vol: 2.807
s5_em_5d_pct: 8.04
s5_div: 0.053
s5_wc_mat: 0.712
s5_updated: "2026-12-24"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 29ba558d573256377b0156ef83379f97e97ef674765ea3191cf8b66d05a3964d
---

# Lam Research Corporation (LRCX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 73.52 / 86.76 |
| Market Cap | $246.31B (Sweet Spot $2B-$80B: No) |
| Price | 197.18 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.882 / 0.083 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6146 / 0.7591 / 0.810 |
| Primary 0.45d Spread / OI / DTE | 9.02% / 288 / 57 |
| 25d Skew Norm / 5d Delta | 0.0960 / 0.0100 |
| 25d Call Wing (Spread / OI) | 11.53% / 672.0 |
| 25d Put Wing (Spread / OI) | 9.71% / 3703.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 34, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: SMH (3.50%), QTUM (0.83%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | No bull traps detected. Strong financials, no customer concentration data, no inventory stall, no dilution. |
| Tribunal Summary | Clean CALL setup. LRCX exhibits fortress balance sheet and strong fundamentals. No material red flags like dilution, churn, or inventory stalls. Standard semi cyclicality is the only headwind. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ACMR]], [[AMAT]], [[KLAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 34.6 | 27.92% | 2.24 | 2.8069 | 8.04% | 0.0526 | 0.712 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $327.23 was 80% above LRCX's recorded price of $181.28 (30 analysts)
- **[medium] `options_pc_ratio_extreme`:** LRCX put/call volume ratio reached the 99th percentile of its 1-year range (2.81): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** LRCX price down 5.8% with significantly lower volume (0 vs 12.83M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-10-22, mat=0.712)
- [MODIFIED] Lam Research Corporation 2027 Q1 10-Q 24
- [MODIFIED] We face significant competition from multiple competitors, and our competitors may be able to develop products or services comparable or superior to those we offer or may adapt more quickly to new tec

### Active Narratives
- Applied Materials Rallies Ahead of Fiscal Q4 Earnings as Chip Equipment Stocks Rebound *(sent=0.5454545454545454)*
- AI Spending Fears Trigger Broad Tech Selloff, Chip Stocks Plunge and Nasdaq Posts Worst Day Since June *(sent=-0.7090909090909091)*
<!-- STAGE5_END -->
