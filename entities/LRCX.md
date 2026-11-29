---
ticker: LRCX
name: "Lam Research Corporation"
pillar: SEMI_SUBSYSTEMS
tier: EMERGING_EDGE
net_score: 70.02
quant_composite_score: 85.01
market_cap: 240702759990.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -16.81
s5_sv_pct: 23.53
s5_dtc: 2.08
s5_pc_vol: 1.054
s5_em_5d_pct: 11.13
s5_div: -0.073
s5_wc_mat: 0.712
s5_updated: "2026-11-29"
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
wiki_state_hash: 7a05af5df991deb9147e5c9f7642845e6fac707de6ff1235d56b5495d25f211f
---

# Lam Research Corporation (LRCX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 70.02 / 85.01 |
| Market Cap | $240.70B (Sweet Spot $2B-$80B: No) |
| Price | 192.69 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.845 / 0.108 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7082 / 1.1375 / 0.623 |
| Primary 0.45d Spread / OI / DTE | 3.34% / 824 / 48 |
| 25d Skew Norm / 5d Delta | 0.2052 / N/A |
| 25d Call Wing (Spread / OI) | 7.02% / 4305.0 |
| 25d Put Wing (Spread / OI) | 7.00% / 897.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 60, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ACMR]], [[AMAT]], [[KLAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -16.81 | 23.53% | 2.08 | 1.054 | 11.13% | -0.0729 | 0.712 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $360.43 sits 87% above current price $192.69 for LRCX (30 analysts)
- **[medium] `sentiment_price_divergence`:** LRCX sentiment reads bearish (-0.07) while the share price rose 4.2% on Nov 27
- **[medium] `options_skew_extreme`:** LRCX 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.

### SEC Item 1A Risk Diff (10-Q 2026-10-22, mat=0.712)
- [MODIFIED] Lam Research Corporation 2027 Q1 10-Q 24
- [MODIFIED] We face significant competition from multiple competitors, and our competitors may be able to develop products or services comparable or superior to those we offer or may adapt more quickly to new tec

### Active Narratives
- Applied Materials Rallies Ahead of Fiscal Q4 Earnings as Chip Equipment Stocks Rebound *(sent=0.5454545454545454)*
- AI Spending Fears Trigger Broad Tech Selloff, Chip Stocks Plunge and Nasdaq Posts Worst Day Since June *(sent=-0.7090909090909091)*
<!-- STAGE5_END -->
