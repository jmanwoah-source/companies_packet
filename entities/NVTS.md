---
ticker: NVTS
name: "Navitas Semiconductor Corp"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -57.84
quant_composite_score: 21.08
market_cap: 1956624653.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -52.33
s5_sv_pct: 37.31
s5_dtc: 3.35
s5_pc_vol: 0.318
s5_em_5d_pct: 12.85
s5_div: 0.078
s5_wc_mat: 0.876
s5_updated: "2026-12-03"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 2d6e7b385d5a8a5a236aa9d01081c425dffaf95e9083f0427c23866c92d7a192
---

# Navitas Semiconductor Corp (NVTS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -57.84 / 21.08 |
| Market Cap | $1.96B (Sweet Spot $2B-$80B: No) |
| Price | 7.26 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.339 / 0.900 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7282 / 1.5641 / 0.466 |
| Primary 0.45d Spread / OI / DTE | 82.71% / 0 / 50 |
| 25d Skew Norm / 5d Delta | 0.5700 / 0.4102 |
| 25d Call Wing (Spread / OI) | 173.33% / 0.0 |
| 25d Put Wing (Spread / OI) | 197.35% / 0.0 |
| Risk Note |  | convexity_gate: spread 82.7%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (1.93%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[POWI]], [[WOLF]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -52.33 | 37.31% | 3.35 | 0.3175 | 12.85% | 0.0778 | 0.876 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[WOLF]]

### PRO Anomalies
- **[medium] `analyst_called_it`:** NVTS rose 26.7% over the 5 sessions to Dec 2. Kevin Cassidy at Rosenblatt Securities raised its price target to $13 on Nov 4, 20 days before the move began. Of the 1 firm that published a price target on NVTS in the 90 days before the move, 1 had revised upward, 0 had revised downward and 0 left targets unchanged.
- **[medium] `analyst_target_divergence`:** Analyst mean target $13.10 sat 58% above NVTS's price of $8.25 when this signal was computed (7 analysts)
- **[medium] `options_pc_ratio_extreme`:** NVTS put/call volume ratio fell to the 3rd percentile of its 1-year range (0.15): call activity is unusually dominant relative to this stock's own history.

### SEC Item 1A Risk Diff (10-Q 2026-11-03, mat=0.876)
- [ADDED] We may experience difficulties integrating Claros, Inc. (“Claros”) and other future acquired businesses into our existing operations, and we may not realize the anticipated benefits of our acquisition
- [MODIFIED] In addition, on or about July 22, 2026, Renesas Electronics Corporation and Renesas Electronics America Inc. (together, "Renesas") filed a lawsuit against us and two of our employees who are former em
<!-- STAGE5_END -->
