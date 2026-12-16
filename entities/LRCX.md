---
ticker: LRCX
name: "Lam Research Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 69.51
quant_composite_score: 84.76
market_cap: 227536497650.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 5.51
s5_sv_pct: 20.74
s5_dtc: 2.24
s5_pc_vol: 1.989
s5_em_5d_pct: 10.1
s5_div: 0.128
s5_wc_mat: 0.712
s5_updated: "2026-12-16"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/tight
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: df7d1976249d84d997da58acadff84ee4c501db96d10ca1116daa5a7ae8331db
---

# Lam Research Corporation (LRCX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 69.51 / 84.76 |
| Market Cap | $227.54B (Sweet Spot $2B-$80B: No) |
| Price | 182.15 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.878 / 0.148 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7117 / 0.8959 / 0.794 |
| Primary 0.45d Spread / OI / DTE | 7.49% / 2841 / 30 |
| 25d Skew Norm / 5d Delta | 0.0478 / -0.0678 |
| 25d Call Wing (Spread / OI) | 13.17% / 1829.0 |
| 25d Put Wing (Spread / OI) | 7.06% / 1190.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (3.53%), QTUM (0.78%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | No bull traps detected. Strong financials, no customer concentration data, no inventory stall, no dilution. |
| Tribunal Summary | Clean CALL setup. LRCX exhibits fortress balance sheet and strong fundamentals. No material red flags like dilution, churn, or inventory stalls. Standard semi cyclicality is the only headwind. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ACMR]], [[AMAT]], [[KLAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.51 | 20.74% | 2.24 | 1.9889 | 10.1% | 0.1276 | 0.712 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[AMAT]], [[KLAC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $344.40 was 101% above LRCX's recorded price of $171.27 (30 analysts)
- **[medium] `options_skew_extreme`:** LRCX 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** LRCX price down 4.2% with significantly lower volume (0 vs 12.66M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-10-22, mat=0.712)
- [MODIFIED] Lam Research Corporation 2027 Q1 10-Q 24
- [MODIFIED] We face significant competition from multiple competitors, and our competitors may be able to develop products or services comparable or superior to those we offer or may adapt more quickly to new tec

### Active Narratives
- Applied Materials Rallies Ahead of Fiscal Q4 Earnings as Chip Equipment Stocks Rebound *(sent=0.5454545454545454)*
- AI Spending Fears Trigger Broad Tech Selloff, Chip Stocks Plunge and Nasdaq Posts Worst Day Since June *(sent=-0.7090909090909091)*
<!-- STAGE5_END -->
