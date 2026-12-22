---
ticker: SWKS
name: "Skyworks Solutions, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -12.33
quant_composite_score: 43.83
market_cap: 19027921312.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 13.56
s5_sv_pct: 67.96
s5_dtc: 6.15
s5_pc_vol: 0.134
s5_em_5d_pct: 7.08
s5_div: 0.12
s5_wc_mat: 0.714
s5_updated: "2026-12-18"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: e95bcfd60f3b653ed8baf48781a592b604d439b3014c71e7c747ba29891448dd
---

# Skyworks Solutions, Inc. (SWKS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -12.33 / 43.83 |
| Market Cap | $19.03B (Sweet Spot $2B-$80B: Yes) |
| Price | 81.02 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.430 / 0.536 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5451 / 0.6038 / 0.903 |
| Primary 0.45d Spread / OI / DTE | 16.51% / 13 / 59 |
| 25d Skew Norm / 5d Delta | 0.0758 / -0.1047 |
| 25d Call Wing (Spread / OI) | 39.18% / 47.0 |
| 25d Put Wing (Spread / OI) | 34.92% / 76.0 |
| Risk Note |  | convexity_gate: OI 13 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.86%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[CRUS]], [[MTSI]], [[QCOM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 13.56 | 67.96% | 6.15 | 0.134 | 7.08% | 0.1197 | 0.714 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** SWKS sentiment reads bullish (1.00) while the share price fell 0.3% on Dec 17
- **[medium] `options_skew_extreme`:** SWKS 25-delta skew steepened to the 95th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** SWKS price up 3.3% with significantly lower volume (0 vs 3.83M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-K 2026-11-10, mat=0.714)
- [MODIFIED] You should carefully consider the risks described below, some of which have manifested and any of which may occur in the future, in addition to the other information contained in this report before ma
- [MODIFIED] •Changes in our effective tax rate may adversely impact our results of operations and cash flow. •We, our customers, and our suppliers are subject to the risks of doing business in China.
<!-- STAGE5_END -->
