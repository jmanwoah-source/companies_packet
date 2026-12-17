---
ticker: SWKS
name: "Skyworks Solutions, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -58.45
quant_composite_score: 20.78
market_cap: 18367979830.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 8.03
s5_sv_pct: 67.05
s5_dtc: 6.15
s5_pc_vol: 0.399
s5_em_5d_pct: 7.84
s5_div: 0.107
s5_wc_mat: 0.714
s5_updated: "2026-12-17"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 370098e07dec07431daf964a0a4459de833a379f27d668a8fb3c5a173df93430
---

# Skyworks Solutions, Inc. (SWKS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -58.45 / 20.78 |
| Market Cap | $18.37B (Sweet Spot $2B-$80B: Yes) |
| Price | 78.21 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.313 / 0.882 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4946 / 0.6701 / 0.738 |
| Primary 0.45d Spread / OI / DTE | 38.96% / 1537 / 29 |
| 25d Skew Norm / 5d Delta | 0.1805 / 0.1689 |
| 25d Call Wing (Spread / OI) | 60.61% / 1803.0 |
| 25d Put Wing (Spread / OI) | 69.31% / 5182.0 |
| Risk Note |  | convexity_gate: spread 39.0% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 47, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (3.15%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[CRUS]], [[MTSI]], [[QCOM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.03 | 67.05% | 6.15 | 0.3992 | 7.84% | 0.1072 | 0.714 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** SWKS 25-delta skew steepened to the 99th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** SWKS price up 3.3% with significantly lower volume (0 vs 3.83M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** SWKS sentiment reads bullish (0.33) while the share price fell 1.4% on Dec 14

### SEC Item 1A Risk Diff (10-K 2026-11-10, mat=0.714)
- [MODIFIED] You should carefully consider the risks described below, some of which have manifested and any of which may occur in the future, in addition to the other information contained in this report before ma
- [MODIFIED] •Changes in our effective tax rate may adversely impact our results of operations and cash flow. •We, our customers, and our suppliers are subject to the risks of doing business in China.
<!-- STAGE5_END -->
