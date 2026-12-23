---
ticker: LRCX
name: "Lam Research Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 78.32
quant_composite_score: 89.16
market_cap: 246311537780.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 5.48
s5_sv_pct: 38.42
s5_dtc: 2.24
s5_pc_vol: 0.787
s5_em_5d_pct: 8.39
s5_div: 0.075
s5_wc_mat: 0.712
s5_updated: "2026-12-23"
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
- signal/sympathy_lag
wiki_state_hash: 6b664c674719892775445beab10136ac1ff107abe6cb63e554f65febe86c78f9
---

# Lam Research Corporation (LRCX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 78.32 / 89.16 |
| Market Cap | $246.31B (Sweet Spot $2B-$80B: No) |
| Price | 197.18 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.976 / 0.080 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6382 / 0.7900 / 0.808 |
| Primary 0.45d Spread / OI / DTE | 10.28% / 283 / 58 |
| 25d Skew Norm / 5d Delta | 0.0738 / -0.0122 |
| 25d Call Wing (Spread / OI) | 11.20% / 1145.0 |
| 25d Put Wing (Spread / OI) | 10.96% / 3693.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 35, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ACMR]], [[AMAT]], [[KLAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.48 | 38.42% | 2.24 | 0.7873 | 8.39% | 0.0746 | 0.712 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[AMAT]], [[KLAC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $327.23 was 81% above LRCX's recorded price of $180.08 (30 analysts)
- **[medium] `price_sentiment_divergence`:** LRCX price down 5.8% with significantly lower volume (0 vs 12.83M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** LRCX sentiment reads bullish (0.21) while the share price fell 3.1% on Dec 21

### SEC Item 1A Risk Diff (10-Q 2026-10-22, mat=0.712)
- [MODIFIED] Lam Research Corporation 2027 Q1 10-Q 24
- [MODIFIED] We face significant competition from multiple competitors, and our competitors may be able to develop products or services comparable or superior to those we offer or may adapt more quickly to new tec

### Active Narratives
- Applied Materials Rallies Ahead of Fiscal Q4 Earnings as Chip Equipment Stocks Rebound *(sent=0.5454545454545454)*
- AI Spending Fears Trigger Broad Tech Selloff, Chip Stocks Plunge and Nasdaq Posts Worst Day Since June *(sent=-0.7090909090909091)*
<!-- STAGE5_END -->
