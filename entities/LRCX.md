---
ticker: LRCX
name: "Lam Research Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 59.68
quant_composite_score: 79.84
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
s5_d30: -1.38
s5_sv_pct: 37.33
s5_dtc: 2.24
s5_pc_vol: 1.956
s5_em_5d_pct: 9.21
s5_div: 0.197
s5_wc_mat: 0.712
s5_updated: "2026-12-18"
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
wiki_state_hash: f24e1c25e0e034f37b496ed2cd2f87d5ba2d94368ac71bb6bd2ad9a43fad0fe4
---

# Lam Research Corporation (LRCX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 59.68 / 79.84 |
| Market Cap | $227.54B (Sweet Spot $2B-$80B: No) |
| Price | 182.15 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.737 / 0.152 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6485 / 0.9922 / 0.654 |
| Primary 0.45d Spread / OI / DTE | 14.14% / 12 / 42 |
| 25d Skew Norm / 5d Delta | 0.0860 / N/A |
| 25d Call Wing (Spread / OI) | 51.16% / 17.0 |
| 25d Put Wing (Spread / OI) | 26.25% / 38.0 |
| Risk Note |  | convexity_gate: OI 12 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 40, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ACMR]], [[AMAT]], [[KLAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -1.38 | 37.33% | 2.24 | 1.9558 | 9.21% | 0.1974 | 0.712 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $334.73 was 67% above LRCX's recorded price of $199.65 (30 analysts)
- **[medium] `price_sentiment_divergence`:** LRCX price up 8.0% with significantly lower volume (0 vs 11.98M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** LRCX price up 7.9% with significantly lower volume (0 vs 11.85M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-10-22, mat=0.712)
- [MODIFIED] Lam Research Corporation 2027 Q1 10-Q 24
- [MODIFIED] We face significant competition from multiple competitors, and our competitors may be able to develop products or services comparable or superior to those we offer or may adapt more quickly to new tec

### Active Narratives
- Applied Materials Rallies Ahead of Fiscal Q4 Earnings as Chip Equipment Stocks Rebound *(sent=0.5454545454545454)*
- AI Spending Fears Trigger Broad Tech Selloff, Chip Stocks Plunge and Nasdaq Posts Worst Day Since June *(sent=-0.7090909090909091)*
<!-- STAGE5_END -->
