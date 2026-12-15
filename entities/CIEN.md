---
ticker: CIEN
name: "Ciena Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 11.2
quant_composite_score: 55.6
market_cap: 34460889660.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 25.2
s5_sv_pct: 38.68
s5_dtc: 1.61
s5_pc_vol: 0.448
s5_em_5d_pct: 11.34
s5_div: 0.269
s5_wc_mat: 0.727
s5_updated: "2026-12-15"
tags:
- pillar/ai_infra
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: e9220348ef27ae0b3835e581a18ae8b8b3f163a6f51ab28f52f579db4a9ef1ed
---

# Ciena Corporation (CIEN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 11.20 / 55.60 |
| Market Cap | $34.46B (Sweet Spot $2B-$80B: Yes) |
| Price | 243.01 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.655 / 0.560 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8487 / 1.0392 / 0.817 |
| Primary 0.45d Spread / OI / DTE | 30.11% / 364 / 31 |
| 25d Skew Norm / 5d Delta | 0.0582 / -0.0648 |
| 25d Call Wing (Spread / OI) | 32.50% / 2211.0 |
| 25d Put Wing (Spread / OI) | 18.83% / 1015.0 |
| Risk Note |  | convexity_gate: spread 30.1% |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-10 (days: -5, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ANET]], [[NOK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 25.2 | 38.68% | 1.61 | 0.4483 | 11.34% | 0.2688 | 0.727 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $376.37 was 50% above CIEN's recorded price of $249.96 (20 analysts)
- **[medium] `options_skew_extreme`:** CIEN 25-delta skew flattened to the 0th percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `volume_spike_anomaly`:** CIEN shows unusual volume spike: 9.78M vs 3.56M average (2.7x normal), indicating increased interest or potential news catalyst

### SEC Item 1A Risk Diff (10-K 2026-12-11, mat=0.727)
- [MODIFIED] Our revenue, gross margin, and operating results may fluctuate significantly and be adversely impacted by a number of factors. Our results of operations are subject to significant, and often difficult
- [MODIFIED] •changes in input costs or other supply chain costs, including due to constrained supply conditions;
<!-- STAGE5_END -->
