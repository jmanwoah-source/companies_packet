---
ticker: SWKS
name: "Skyworks Solutions, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -35.32
quant_composite_score: 32.34
market_cap: 18367979830.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 1.34
s5_sv_pct: 64.11
s5_dtc: 6.15
s5_pc_vol: 0.235
s5_em_5d_pct: 7.56
s5_div: 0.151
s5_wc_mat: 0.714
s5_updated: "2026-12-15"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 880a87c9057613c62862d8f0bd6add6293ca722db0e5881ad39c783993d750e1
---

# Skyworks Solutions, Inc. (SWKS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -35.32 / 32.34 |
| Market Cap | $18.37B (Sweet Spot $2B-$80B: Yes) |
| Price | 78.21 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.407 / 0.721 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5823 / 0.6666 / 0.874 |
| Primary 0.45d Spread / OI / DTE | 72.00% / 1527 / 31 |
| 25d Skew Norm / 5d Delta | 0.0464 / -0.0355 |
| 25d Call Wing (Spread / OI) | 42.86% / 1801.0 |
| 25d Put Wing (Spread / OI) | 39.08% / 2461.0 |
| Risk Note |  | convexity_gate: spread 72.0% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (3.15%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[CRUS]], [[MTSI]], [[QCOM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.34 | 64.11% | 6.15 | 0.2348 | 7.56% | 0.1509 | 0.714 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** SWKS sentiment reads bullish (0.33) while the share price fell 1.4% on Dec 14
- **[medium] `price_sentiment_divergence`:** SWKS price down 3.7% with lower than average volume (2.24M vs 3.81M average, 0.6x), weak move that may not be sustainable
- **[high] `short_volume_ratio_spike`:** Short selling pressure on SWKS surged to 461% of volume, well above its 20-day avg of 27%

### SEC Item 1A Risk Diff (10-K 2026-11-10, mat=0.714)
- [MODIFIED] You should carefully consider the risks described below, some of which have manifested and any of which may occur in the future, in addition to the other information contained in this report before ma
- [MODIFIED] •Changes in our effective tax rate may adversely impact our results of operations and cash flow. •We, our customers, and our suppliers are subject to the risks of doing business in China.
<!-- STAGE5_END -->
