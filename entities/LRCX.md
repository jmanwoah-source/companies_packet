---
ticker: LRCX
name: "Lam Research Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 77.05
quant_composite_score: 88.53
market_cap: 223664067550.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -6.86
s5_sv_pct: 27.39
s5_dtc: 3.18
s5_pc_vol: 0.559
s5_em_5d_pct: 7.84
s5_div: 0.018
s5_wc_mat: 0.712
s5_updated: "2026-12-25"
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
wiki_state_hash: a43e09ff73582b9afcb46adc6df8e16d8d4eb10a34d99c1af274734c74b40083
---

# Lam Research Corporation (LRCX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 77.05 / 88.53 |
| Market Cap | $223.66B (Sweet Spot $2B-$80B: No) |
| Price | 179.05 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.910 / 0.042 |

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

- Earnings: 2027-01-27 (days: 32, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ACMR]], [[AMAT]], [[KLAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -6.86 | 27.39% | 3.18 | 0.5594 | 7.84% | 0.0179 | 0.712 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[AMAT]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $327.23 was 82% above LRCX's recorded price of $179.05 (30 analysts)
- **[high] `volume_drop_anomaly`:** LRCX shows unusual volume drop: 3.76M vs 12.14M average (0.3x normal), indicating decreased interest or consolidation phase
- **[medium] `options_pc_ratio_extreme`:** LRCX put/call volume ratio reached the 99th percentile of its 1-year range (2.81): put activity is unusually heavy relative to this stock's own history.

### SEC Item 1A Risk Diff (10-Q 2026-10-22, mat=0.712)
- [MODIFIED] Lam Research Corporation 2027 Q1 10-Q 24
- [MODIFIED] We face significant competition from multiple competitors, and our competitors may be able to develop products or services comparable or superior to those we offer or may adapt more quickly to new tec

### Active Narratives
- Applied Materials Rallies Ahead of Fiscal Q4 Earnings as Chip Equipment Stocks Rebound *(sent=0.5454545454545454)*
- AI Spending Fears Trigger Broad Tech Selloff, Chip Stocks Plunge and Nasdaq Posts Worst Day Since June *(sent=-0.7090909090909091)*
<!-- STAGE5_END -->
