---
ticker: PTC
name: "PTC Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 0.1
quant_composite_score: 50.05
market_cap: 21471518601.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -18.64
s5_sv_pct: 33.18
s5_dtc: 2.88
s5_pc_vol: 0.0
s5_em_5d_pct: 1.24
s5_div: -0.2
s5_wc_mat: 0.741
s5_updated: "2026-12-31"
tags:
- pillar/ai_infra
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 10070234f4f4920f8a0e75b00b14ea004d668c88c3fdcfa92b9a35dcf676c5f7
---

# PTC Inc. (PTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 0.10 / 50.05 |
| Market Cap | $21.47B (Sweet Spot $2B-$80B: Yes) |
| Price | 196.94 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.530 / 0.529 |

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

- Earnings: 2027-02-03 (days: 34, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: ROBO (1.24%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ADSK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -18.64 | 33.18% | 2.88 | 0.0 | 1.24% | -0.1996 | 0.741 |

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** PTC put/call volume ratio fell to the 3rd percentile of its 1-year range (0.00): call activity is unusually dominant relative to this stock's own history.
- **[medium] `volume_drop_anomaly`:** PTC shows unusual volume drop: 540.91K vs 1.28M average (0.4x normal), indicating decreased interest or consolidation phase
- **[high] `volume_drop_anomaly`:** PTC shows unusual volume drop: 409.13K vs 1.28M average (0.3x normal), indicating decreased interest or consolidation phase

### SEC Item 1A Risk Diff (10-K 2026-11-20, mat=0.741)
- [MODIFIED] I. Risks Related to Our Products, Technology, and Competitive Position
- [MODIFIED] We have implemented and continue to implement measures intended to maintain the security and integrity of our products, source code and IT systems. The potential for a material security breach or syst
<!-- STAGE5_END -->
