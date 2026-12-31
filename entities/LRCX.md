---
ticker: LRCX
name: "Lam Research Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 75.63
quant_composite_score: 87.82
market_cap: 223664067550.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -3.85
s5_sv_pct: 28.91
s5_dtc: 3.18
s5_pc_vol: 2.012
s5_em_5d_pct: 9.97
s5_div: 0.04
s5_wc_mat: 0.712
s5_updated: "2026-12-31"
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
wiki_state_hash: f17d07b4c38fd2732e0a7ab31cc63ac60a9c6ceac9657c116a95008550e34cd2
---

# Lam Research Corporation (LRCX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 75.63 / 87.82 |
| Market Cap | $223.66B (Sweet Spot $2B-$80B: No) |
| Price | 179.05 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.874 / 0.034 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6995 / 0.7074 / 0.989 |
| Primary 0.45d Spread / OI / DTE | 0.00% / 243 / 50 |
| 25d Skew Norm / 5d Delta | 0.0912 / N/A |
| 25d Call Wing (Spread / OI) | 15.25% / 620.0 |
| 25d Put Wing (Spread / OI) | 11.02% / 675.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 27, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: SMH (4.10%), QTUM (1.04%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | No bull traps detected. Strong financials, no customer concentration data, no inventory stall, no dilution. |
| Tribunal Summary | Clean CALL setup. LRCX exhibits fortress balance sheet and strong fundamentals. No material red flags like dilution, churn, or inventory stalls. Standard semi cyclicality is the only headwind. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ACMR]], [[AMAT]], [[KLAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -3.85 | 28.91% | 3.18 | 2.0116 | 9.97% | 0.0402 | 0.712 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $327.23 was 86% above LRCX's recorded price of $175.84 (30 analysts)
- **[medium] `price_sentiment_divergence`:** LRCX price down 3.0% with lower than average volume (9.31M vs 11.85M average, 0.8x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** LRCX price down 2.5% with significantly lower volume (0 vs 12.07M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-10-22, mat=0.712)
- [MODIFIED] Lam Research Corporation 2027 Q1 10-Q 24
- [MODIFIED] We face significant competition from multiple competitors, and our competitors may be able to develop products or services comparable or superior to those we offer or may adapt more quickly to new tec

### Active Narratives
- Applied Materials Rallies Ahead of Fiscal Q4 Earnings as Chip Equipment Stocks Rebound *(sent=0.5454545454545454)*
- AI Spending Fears Trigger Broad Tech Selloff, Chip Stocks Plunge and Nasdaq Posts Worst Day Since June *(sent=-0.7090909090909091)*
<!-- STAGE5_END -->
