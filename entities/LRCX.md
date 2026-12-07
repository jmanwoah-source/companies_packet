---
ticker: LRCX
name: "Lam Research Corporation"
pillar: SEMI_SUBSYSTEMS
tier: GOLDEN
net_score: 90.19
quant_composite_score: 95.09
market_cap: 245462101500.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 5.88
s5_sv_pct: 19.83
s5_dtc: 2.08
s5_pc_vol: 1.119
s5_em_5d_pct: 9.9
s5_div: 0.138
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/golden
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: a4e090068b45beaaa9aacc81dad74350777d9c05a5ae06aabe13a51fc53dcb1e
---

# Lam Research Corporation (LRCX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 90.19 / 95.09 |
| Market Cap | $245.46B (Sweet Spot $2B-$80B: No) |
| Price | 196.50 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 1.312 / 0.052 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7051 / 1.0285 / 0.686 |
| Primary 0.45d Spread / OI / DTE | 16.30% / 4 / 46 |
| 25d Skew Norm / 5d Delta | 0.1249 / 0.0132 |
| 25d Call Wing (Spread / OI) | 19.30% / 28.0 |
| 25d Put Wing (Spread / OI) | 20.73% / 0.0 |
| Risk Note |  | convexity_gate: OI 4 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 51, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ACMR]], [[AMAT]], [[KLAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.88 | 19.83% | 2.08 | 1.1189 | 9.9% | 0.1382 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $357.40 was 81% above LRCX's recorded price of $196.50 (30 analysts)
- **[medium] `sentiment_anomaly`:** LRCX showing significant sentiment anomaly: 1.00 (2.8σ above its recent baseline)
- **[medium] `sentiment_3std_deviation`:** LRCX Sentiment is significantly above, 3.2 standard deviations above baseline (current: 1.00, baseline: 0.02)

### SEC Item 1A Risk Diff (10-Q 2026-10-22, mat=0.712)
- [MODIFIED] Lam Research Corporation 2027 Q1 10-Q 24
- [MODIFIED] We face significant competition from multiple competitors, and our competitors may be able to develop products or services comparable or superior to those we offer or may adapt more quickly to new tec

### Active Narratives
- Applied Materials Rallies Ahead of Fiscal Q4 Earnings as Chip Equipment Stocks Rebound *(sent=0.5454545454545454)*
- AI Spending Fears Trigger Broad Tech Selloff, Chip Stocks Plunge and Nasdaq Posts Worst Day Since June *(sent=-0.7090909090909091)*
<!-- STAGE5_END -->
