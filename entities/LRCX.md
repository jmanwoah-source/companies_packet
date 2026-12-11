---
ticker: LRCX
name: "Lam Research Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 49.51
quant_composite_score: 74.75
market_cap: 245462101500.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -43.06
s5_sv_pct: 35.45
s5_dtc: 2.24
s5_pc_vol: 2.556
s5_em_5d_pct: 10.52
s5_div: 0.156
s5_wc_mat: 0.712
s5_updated: "2026-12-11"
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
wiki_state_hash: a8362bc8b59688e498041a026e4648cf8f583956bdd142b21737cf95562e8f7b
---

# Lam Research Corporation (LRCX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 49.51 / 74.75 |
| Market Cap | $245.46B (Sweet Spot $2B-$80B: No) |
| Price | 196.50 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.652 / 0.191 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7173 / 0.9072 / 0.791 |
| Primary 0.45d Spread / OI / DTE | 10.77% / 1646 / 35 |
| 25d Skew Norm / 5d Delta | 0.1156 / -0.0093 |
| 25d Call Wing (Spread / OI) | 14.63% / 1504.0 |
| 25d Put Wing (Spread / OI) | 16.25% / 1388.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 47, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ACMR]], [[AMAT]], [[KLAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -43.06 | 35.45% | 2.24 | 2.556 | 10.52% | 0.1563 | 0.712 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $352.07 was 97% above LRCX's recorded price of $177.87 (30 analysts)
- **[medium] `options_pc_ratio_extreme`:** LRCX put/call volume ratio reached the 96th percentile of its 1-year range (2.56): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** LRCX price down 7.2% with significantly lower volume (0 vs 13.90M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-10-22, mat=0.712)
- [MODIFIED] Lam Research Corporation 2027 Q1 10-Q 24
- [MODIFIED] We face significant competition from multiple competitors, and our competitors may be able to develop products or services comparable or superior to those we offer or may adapt more quickly to new tec

### Active Narratives
- Applied Materials Rallies Ahead of Fiscal Q4 Earnings as Chip Equipment Stocks Rebound *(sent=0.5454545454545454)*
- AI Spending Fears Trigger Broad Tech Selloff, Chip Stocks Plunge and Nasdaq Posts Worst Day Since June *(sent=-0.7090909090909091)*
<!-- STAGE5_END -->
