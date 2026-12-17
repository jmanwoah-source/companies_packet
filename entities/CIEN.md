---
ticker: CIEN
name: "Ciena Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -27.19
quant_composite_score: 36.41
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
s5_d30: -27.85
s5_sv_pct: 56.18
s5_dtc: 1.61
s5_pc_vol: 0.324
s5_em_5d_pct: 10.93
s5_div: 0.192
s5_wc_mat: 0.727
s5_updated: "2026-12-17"
tags:
- pillar/ai_infra
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: a1a89f15cfef8d584af1e04c2a8063bbfda40ab74b66ecfb9f6400e30628cbd9
---

# Ciena Corporation (CIEN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -27.19 / 36.41 |
| Market Cap | $34.46B (Sweet Spot $2B-$80B: Yes) |
| Price | 243.01 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.435 / 0.672 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7088 / 1.0964 / 0.646 |
| Primary 0.45d Spread / OI / DTE | 24.50% / 0 / 43 |
| 25d Skew Norm / 5d Delta | 0.1570 / -0.0199 |
| 25d Call Wing (Spread / OI) | 120.50% / 0.0 |
| 25d Put Wing (Spread / OI) | 59.00% / 1.0 |
| Risk Note |  | convexity_gate: spread 24.5%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-10 (days: -7, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ANET]], [[NOK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -27.85 | 56.18% | 1.61 | 0.3241 | 10.93% | 0.1915 | 0.727 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $375.12 was 34% above CIEN's recorded price of $279.42 (21 analysts)
- **[medium] `options_pc_ratio_extreme`:** CIEN put/call volume ratio fell to the 2nd percentile of its 1-year range (0.32): call activity is unusually dominant relative to this stock's own history.
- **[medium] `analyst_reaction`:** After the Dec 10 print (before open), 6 of 20 covering firms have moved so far: 4 lowered their target (Raymond James's Simon Leopold to $399, B of A Securities's Tal Liani to $440, 2 others), 1 initiated coverage (Susquehanna at Positive), 1 published a price target (TD Cowen's Sean O'Loughlin to $310). 14 firms have not published since.

### SEC Item 1A Risk Diff (10-K 2026-12-11, mat=0.727)
- [MODIFIED] Our revenue, gross margin, and operating results may fluctuate significantly and be adversely impacted by a number of factors. Our results of operations are subject to significant, and often difficult
- [MODIFIED] •changes in input costs or other supply chain costs, including due to constrained supply conditions;
<!-- STAGE5_END -->
