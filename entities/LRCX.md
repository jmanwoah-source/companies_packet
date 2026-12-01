---
ticker: LRCX
name: "Lam Research Corporation"
pillar: SEMI_SUBSYSTEMS
tier: EMERGING_EDGE
net_score: 81.38
quant_composite_score: 90.69
market_cap: 240702759990.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 15.4
s5_sv_pct: 41.26
s5_dtc: 2.08
s5_pc_vol: 0.726
s5_em_5d_pct: 9.9
s5_div: -0.056
s5_wc_mat: 0.712
s5_updated: "2026-12-01"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/emerging_edge
- gate/approved
- liquidity/tight
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: adf0d64f86b57d2275b2b8b0348d90e171493355932e5ee586f81f4dd622c8b9
---

# Lam Research Corporation (LRCX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 81.38 / 90.69 |
| Market Cap | $240.70B (Sweet Spot $2B-$80B: No) |
| Price | 192.69 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 1.027 / 0.059 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6234 / 1.1579 / 0.538 |
| Primary 0.45d Spread / OI / DTE | 4.91% / 1015 / 45 |
| 25d Skew Norm / 5d Delta | 0.0940 / N/A |
| 25d Call Wing (Spread / OI) | 6.76% / 4297.0 |
| 25d Put Wing (Spread / OI) | 6.74% / 1474.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 57, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ACMR]], [[AMAT]], [[KLAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 15.4 | 41.26% | 2.08 | 0.7257 | 9.9% | -0.0559 | 0.712 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[AMAT]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $360.43 sits 81% above current price $198.08 for LRCX (30 analysts)
- **[medium] `sentiment_anomaly`:** LRCX showing significant sentiment anomaly: 1.00 (2.8σ above its recent baseline)
- **[medium] `sentiment_3std_deviation`:** LRCX Sentiment is significantly above, 3.2 standard deviations above baseline (current: 1.00, baseline: 0.02)

### SEC Item 1A Risk Diff (10-Q 2026-10-22, mat=0.712)
- [MODIFIED] Lam Research Corporation 2027 Q1 10-Q 24
- [MODIFIED] We face significant competition from multiple competitors, and our competitors may be able to develop products or services comparable or superior to those we offer or may adapt more quickly to new tec

### Active Narratives
- Applied Materials Rallies Ahead of Fiscal Q4 Earnings as Chip Equipment Stocks Rebound *(sent=0.5454545454545454)*
- AI Spending Fears Trigger Broad Tech Selloff, Chip Stocks Plunge and Nasdaq Posts Worst Day Since June *(sent=-0.7090909090909091)*
<!-- STAGE5_END -->
