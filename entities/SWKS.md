---
ticker: SWKS
name: "Skyworks Solutions, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -3.85
quant_composite_score: 48.07
market_cap: 19027921312.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -9.5
s5_sv_pct: 80.71
s5_dtc: 6.15
s5_pc_vol: 0.326
s5_em_5d_pct: 6.87
s5_div: null
s5_wc_mat: 0.714
s5_updated: "2026-12-23"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: be8d97f9c1282a0a2c0a7547d33111e9e85e02da788f12f30171c72fbbc51524
---

# Skyworks Solutions, Inc. (SWKS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -3.85 / 48.07 |
| Market Cap | $19.03B (Sweet Spot $2B-$80B: Yes) |
| Price | 81.02 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.491 / 0.524 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5591 / 0.5866 / 0.953 |
| Primary 0.45d Spread / OI / DTE | 40.00% / 18 / 58 |
| 25d Skew Norm / 5d Delta | 0.0157 / -0.0960 |
| 25d Call Wing (Spread / OI) | 64.00% / 58.0 |
| 25d Put Wing (Spread / OI) | 46.15% / 76.0 |
| Risk Note |  | convexity_gate: spread 40.0%; OI 18 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 41, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.86%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[CRUS]], [[MTSI]], [[QCOM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.5 | 80.71% | 6.15 | 0.3256 | 6.87% | None | 0.714 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** SWKS price down 2.1% with lower than average volume (2.24M vs 3.51M average, 0.6x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** SWKS sentiment reads bullish (1.00) while the share price fell 0.3% on Dec 17
- **[medium] `options_skew_extreme`:** SWKS 25-delta skew steepened to the 95th percentile of its 1-year range: demand for downside protection is unusually strong.

### SEC Item 1A Risk Diff (10-K 2026-11-10, mat=0.714)
- [MODIFIED] You should carefully consider the risks described below, some of which have manifested and any of which may occur in the future, in addition to the other information contained in this report before ma
- [MODIFIED] •Changes in our effective tax rate may adversely impact our results of operations and cash flow. •We, our customers, and our suppliers are subject to the risks of doing business in China.
<!-- STAGE5_END -->
