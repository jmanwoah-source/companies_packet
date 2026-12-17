---
ticker: LRCX
name: "Lam Research Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 57.17
quant_composite_score: 78.59
market_cap: 227536497650.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -16.48
s5_sv_pct: 25.11
s5_dtc: 2.24
s5_pc_vol: 1.016
s5_em_5d_pct: 9.9
s5_div: 0.32
s5_wc_mat: 0.712
s5_updated: "2026-12-17"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 4eeca86a6076e4d820e5ebd761f56982a9050b60575afa3c97e2e4ce188d0a5e
---

# Lam Research Corporation (LRCX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 57.17 / 78.59 |
| Market Cap | $227.54B (Sweet Spot $2B-$80B: No) |
| Price | 182.15 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.709 / 0.156 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6699 / 0.9472 / 0.707 |
| Primary 0.45d Spread / OI / DTE | 14.84% / 10 / 43 |
| 25d Skew Norm / 5d Delta | 0.0951 / -0.0205 |
| 25d Call Wing (Spread / OI) | 30.96% / 18.0 |
| 25d Put Wing (Spread / OI) | 15.12% / 38.0 |
| Risk Note |  | convexity_gate: OI 10 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 41, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ACMR]], [[AMAT]], [[KLAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -16.48 | 25.11% | 2.24 | 1.0157 | 9.9% | 0.3203 | 0.712 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $344.40 was 86% above LRCX's recorded price of $184.87 (30 analysts)
- **[medium] `price_sentiment_divergence`:** LRCX price up 7.9% with significantly lower volume (0 vs 11.85M average, 0.0x), weak move that may not be sustainable
- **[medium] `options_skew_extreme`:** LRCX 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.

### SEC Item 1A Risk Diff (10-Q 2026-10-22, mat=0.712)
- [MODIFIED] Lam Research Corporation 2027 Q1 10-Q 24
- [MODIFIED] We face significant competition from multiple competitors, and our competitors may be able to develop products or services comparable or superior to those we offer or may adapt more quickly to new tec

### Active Narratives
- Applied Materials Rallies Ahead of Fiscal Q4 Earnings as Chip Equipment Stocks Rebound *(sent=0.5454545454545454)*
- AI Spending Fears Trigger Broad Tech Selloff, Chip Stocks Plunge and Nasdaq Posts Worst Day Since June *(sent=-0.7090909090909091)*
<!-- STAGE5_END -->
