---
ticker: LRCX
name: "Lam Research Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 53.67
quant_composite_score: 76.83
market_cap: 245462101500.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -25.24
s5_sv_pct: 34.83
s5_dtc: 2.08
s5_pc_vol: 1.145
s5_em_5d_pct: 10.03
s5_div: 0.2
s5_wc_mat: 0.712
s5_updated: "2026-12-09"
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
wiki_state_hash: de00b80f2f815d3abb8adaf841c79bb14dcb6181f8166f152393fe93370a405b
---

# Lam Research Corporation (LRCX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 53.67 / 76.83 |
| Market Cap | $245.46B (Sweet Spot $2B-$80B: No) |
| Price | 196.50 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.765 / 0.256 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6876 / 0.9079 / 0.757 |
| Primary 0.45d Spread / OI / DTE | 2.61% / 2798 / 37 |
| 25d Skew Norm / 5d Delta | 0.1389 / 0.0568 |
| 25d Call Wing (Spread / OI) | 13.61% / 3500.0 |
| 25d Put Wing (Spread / OI) | 15.76% / 1360.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (3.69%), QTUM (0.86%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | No bull traps detected. Strong financials, no customer concentration data, no inventory stall, no dilution. |
| Tribunal Summary | Clean CALL setup. LRCX exhibits fortress balance sheet and strong fundamentals. No material red flags like dilution, churn, or inventory stalls. Standard semi cyclicality is the only headwind. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ACMR]], [[AMAT]], [[KLAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -25.24 | 34.83% | 2.08 | 1.1445 | 10.03% | 0.1998 | 0.712 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $357.40 was 89% above LRCX's recorded price of $188.97 (30 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on LRCX surged to 57% of volume, well above its 20-day avg of 12%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on LRCX surged to 68% of volume, well above its 20-day avg of 12%

### SEC Item 1A Risk Diff (10-Q 2026-10-22, mat=0.712)
- [MODIFIED] Lam Research Corporation 2027 Q1 10-Q 24
- [MODIFIED] We face significant competition from multiple competitors, and our competitors may be able to develop products or services comparable or superior to those we offer or may adapt more quickly to new tec

### Active Narratives
- Applied Materials Rallies Ahead of Fiscal Q4 Earnings as Chip Equipment Stocks Rebound *(sent=0.5454545454545454)*
- AI Spending Fears Trigger Broad Tech Selloff, Chip Stocks Plunge and Nasdaq Posts Worst Day Since June *(sent=-0.7090909090909091)*
<!-- STAGE5_END -->
