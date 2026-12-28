---
ticker: SWKS
name: "Skyworks Solutions, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -34.28
quant_composite_score: 32.86
market_cap: 18421996393.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 61.76
s5_dtc: 7.95
s5_pc_vol: 0.374
s5_em_5d_pct: 6.46
s5_div: null
s5_wc_mat: 0.714
s5_updated: "2026-12-28"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 945f9419966354acf0b5bb4a2297acd1a167a079b304aabde0e495497424b1c6
---

# Skyworks Solutions, Inc. (SWKS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -34.28 / 32.86 |
| Market Cap | $18.42B (Sweet Spot $2B-$80B: Yes) |
| Price | 78.44 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.364 / 0.668 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5305 / 0.5576 / 0.951 |
| Primary 0.45d Spread / OI / DTE | 16.00% / 18 / 53 |
| 25d Skew Norm / 5d Delta | 0.1384 / 0.1227 |
| 25d Call Wing (Spread / OI) | 25.00% / 58.0 |
| 25d Put Wing (Spread / OI) | 32.48% / 86.0 |
| Risk Note |  | convexity_gate: OI 18 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 36, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.50%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[CRUS]], [[MTSI]], [[QCOM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 61.76% | 7.95 | 0.3737 | 6.46% | None | 0.714 |

### PRO Anomalies
- **[medium] `short_interest_spike`:** Short interest in SWKS rose 35% to 28.63M shares (19.1% of float, ~8.0 days to cover)
- **[high] `volume_drop_anomaly`:** SWKS shows unusual volume drop: 635.41K vs 2.75M average (0.2x normal), indicating decreased interest or consolidation phase
- **[medium] `sentiment_price_divergence`:** SWKS sentiment reads bullish (0.50) while the share price fell 0.9% on Dec 23

### SEC Item 1A Risk Diff (10-K 2026-11-10, mat=0.714)
- [MODIFIED] You should carefully consider the risks described below, some of which have manifested and any of which may occur in the future, in addition to the other information contained in this report before ma
- [MODIFIED] •Changes in our effective tax rate may adversely impact our results of operations and cash flow. •We, our customers, and our suppliers are subject to the risks of doing business in China.
<!-- STAGE5_END -->
