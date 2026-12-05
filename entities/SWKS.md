---
ticker: SWKS
name: "Skyworks Solutions, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 15.12
quant_composite_score: 57.56
market_cap: 19185273908.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 24.34
s5_sv_pct: 76.58
s5_dtc: 4.54
s5_pc_vol: 0.32
s5_em_5d_pct: 6.94
s5_div: -0.134
s5_wc_mat: 0.714
s5_updated: "2026-12-04"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: fa98304d2202c09dece705bffb27624d6fd22f0d4a1e71d3bd872b95db9b3a2f
---

# Skyworks Solutions, Inc. (SWKS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 15.12 / 57.56 |
| Market Cap | $19.19B (Sweet Spot $2B-$80B: Yes) |
| Price | 81.69 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.584 / 0.455 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 59, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (3.03%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[CRUS]], [[MTSI]], [[QCOM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 24.34 | 76.58% | 4.54 | 0.3199 | 6.94% | -0.1339 | 0.714 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** SWKS sentiment reads bearish (-0.33) while the share price rose 6.0% on Dec 3
- **[medium] `options_skew_extreme`:** SWKS 25-delta skew steepened to the 95th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `volume_spike_anomaly`:** SWKS shows unusual volume spike: 8.23M vs 3.55M average (2.3x normal), indicating increased interest or potential news catalyst

### SEC Item 1A Risk Diff (10-K 2026-11-10, mat=0.714)
- [MODIFIED] You should carefully consider the risks described below, some of which have manifested and any of which may occur in the future, in addition to the other information contained in this report before ma
- [MODIFIED] •Changes in our effective tax rate may adversely impact our results of operations and cash flow. •We, our customers, and our suppliers are subject to the risks of doing business in China.
<!-- STAGE5_END -->
