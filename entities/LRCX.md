---
ticker: LRCX
name: "Lam Research Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 58.3
quant_composite_score: 79.15
market_cap: 227536497650.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 1.79
s5_sv_pct: 27.4
s5_dtc: 2.24
s5_pc_vol: 1.083
s5_em_5d_pct: 9.83
s5_div: 0.009
s5_wc_mat: 0.712
s5_updated: "2026-12-14"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 22a6db4e41abd6986a52073424970eb8000dbf110392ce59bf6b38a96f4b20a0
---

# Lam Research Corporation (LRCX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 58.30 / 79.15 |
| Market Cap | $227.54B (Sweet Spot $2B-$80B: No) |
| Price | 182.15 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / OK |
| Bull / Bear Edge | 0.715 / 0.148 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7196 / 0.9160 / 0.786 |
| Primary 0.45d Spread / OI / DTE | 14.45% / 1279 / 32 |
| 25d Skew Norm / 5d Delta | 0.0718 / -0.0671 |
| 25d Call Wing (Spread / OI) | 11.06% / 2785.0 |
| 25d Put Wing (Spread / OI) | 6.65% / 1384.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 44, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ACMR]], [[AMAT]], [[KLAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.79 | 27.4% | 2.24 | 1.0828 | 9.83% | 0.0087 | 0.712 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $348.57 was 91% above LRCX's recorded price of $182.15 (30 analysts)
- **[medium] `options_pc_ratio_extreme`:** LRCX put/call volume ratio reached the 96th percentile of its 1-year range (2.56): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** LRCX price down 7.2% with significantly lower volume (0 vs 13.90M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-10-22, mat=0.712)
- [MODIFIED] Lam Research Corporation 2027 Q1 10-Q 24
- [MODIFIED] We face significant competition from multiple competitors, and our competitors may be able to develop products or services comparable or superior to those we offer or may adapt more quickly to new tec

### Active Narratives
- Applied Materials Rallies Ahead of Fiscal Q4 Earnings as Chip Equipment Stocks Rebound *(sent=0.5454545454545454)*
- AI Spending Fears Trigger Broad Tech Selloff, Chip Stocks Plunge and Nasdaq Posts Worst Day Since June *(sent=-0.7090909090909091)*
<!-- STAGE5_END -->
