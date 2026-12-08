---
ticker: LRCX
name: "Lam Research Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 46.1
quant_composite_score: 73.05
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
s5_d30: -17.46
s5_sv_pct: 27.77
s5_dtc: 2.08
s5_pc_vol: 0.623
s5_em_5d_pct: 10.31
s5_div: 0.174
s5_wc_mat: 0.712
s5_updated: "2026-12-08"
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
wiki_state_hash: db42a7a6d3189e178068de864754d4825033c8f66f10e939d6874d4c1e8200e4
---

# Lam Research Corporation (LRCX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 46.10 / 73.05 |
| Market Cap | $245.46B (Sweet Spot $2B-$80B: No) |
| Price | 196.50 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.599 / 0.175 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7353 / 0.9811 / 0.749 |
| Primary 0.45d Spread / OI / DTE | 9.06% / 1400 / 38 |
| 25d Skew Norm / 5d Delta | 0.1085 / -0.0032 |
| 25d Call Wing (Spread / OI) | 12.02% / 3395.0 |
| 25d Put Wing (Spread / OI) | 15.72% / 1672.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 50, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ACMR]], [[AMAT]], [[KLAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -17.46 | 27.77% | 2.08 | 0.6228 | 10.31% | 0.1738 | 0.712 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[KLAC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $357.40 was 87% above LRCX's recorded price of $190.42 (30 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on LRCX surged to 68% of volume, well above its 20-day avg of 12%
- **[medium] `price_sentiment_divergence`:** LRCX price down 3.1% with lower than average volume (10.82M vs 13.59M average, 0.8x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-10-22, mat=0.712)
- [MODIFIED] Lam Research Corporation 2027 Q1 10-Q 24
- [MODIFIED] We face significant competition from multiple competitors, and our competitors may be able to develop products or services comparable or superior to those we offer or may adapt more quickly to new tec

### Active Narratives
- Applied Materials Rallies Ahead of Fiscal Q4 Earnings as Chip Equipment Stocks Rebound *(sent=0.5454545454545454)*
- AI Spending Fears Trigger Broad Tech Selloff, Chip Stocks Plunge and Nasdaq Posts Worst Day Since June *(sent=-0.7090909090909091)*
<!-- STAGE5_END -->
