---
ticker: CIEN
name: "Ciena Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -13.28
quant_composite_score: 43.36
market_cap: 34460889660.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 8.03
s5_sv_pct: 47.62
s5_dtc: 1.61
s5_pc_vol: 1.081
s5_em_5d_pct: 10.93
s5_div: 0.306
s5_wc_mat: 0.727
s5_updated: "2026-12-14"
tags:
- pillar/ai_infra
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: bf495e8bcffbbf5e4a0e324ce74391412b8dfb6da17aee00a37b98bedc2a353f
---

# Ciena Corporation (CIEN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -13.28 / 43.36 |
| Market Cap | $34.46B (Sweet Spot $2B-$80B: Yes) |
| Price | 243.01 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / OK |
| Bull / Bear Edge | 0.535 / 0.649 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7765 / 1.0407 / 0.746 |
| Primary 0.45d Spread / OI / DTE | 47.56% / 205 / 32 |
| 25d Skew Norm / 5d Delta | 0.1007 / 0.0637 |
| 25d Call Wing (Spread / OI) | 17.99% / 250.0 |
| 25d Put Wing (Spread / OI) | 8.87% / 493.0 |
| Risk Note |  | convexity_gate: spread 47.6% |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-10 (days: -4, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ANET]], [[NOK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.03 | 47.62% | 1.61 | 1.0812 | 10.93% | 0.3065 | 0.727 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ANET]]

### PRO Anomalies
- **[medium] `volume_spike_anomaly`:** CIEN shows unusual volume spike: 9.78M vs 3.56M average (2.7x normal), indicating increased interest or potential news catalyst
- **[high] `sec_filing_risk_change`:** CIEN heavily rewrote the Risk Factors section in its new 10-K (filed 2026-12-11) vs the prior 10-K; change score 0.73 on a 0 to 1 scale
- **[medium] `analyst_reaction`:** After the Dec 10 print (before open), 5 of 19 covering firms have moved so far: 4 lowered their target (Raymond James's Simon Leopold to $399, B of A Securities's Tal Liani to $440, 2 others), 1 published a price target (TD Cowen's Sean O'Loughlin to $310). 14 firms have not published since.

### SEC Item 1A Risk Diff (10-K 2026-12-11, mat=0.727)
- [MODIFIED] Our revenue, gross margin, and operating results may fluctuate significantly and be adversely impacted by a number of factors. Our results of operations are subject to significant, and often difficult
- [MODIFIED] •changes in input costs or other supply chain costs, including due to constrained supply conditions;
<!-- STAGE5_END -->
