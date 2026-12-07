---
ticker: PTC
name: "PTC Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -11.13
quant_composite_score: 44.43
market_cap: 21423547299.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -14.45
s5_sv_pct: 24.67
s5_dtc: 2.03
s5_pc_vol: 0.026
s5_em_5d_pct: 0.76
s5_div: -0.305
s5_wc_mat: 0.741
s5_updated: "2026-12-07"
tags:
- pillar/ai_infra
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/filing_risk
wiki_state_hash: c80bfe0cb5693ed0f93cd0f57a6db5bb454678ce6bfa9dfe4a488c0aadef62ff
---

# PTC Inc. (PTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -11.13 / 44.43 |
| Market Cap | $21.42B (Sweet Spot $2B-$80B: Yes) |
| Price | 196.50 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.460 / 0.555 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.96%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ADSK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -14.45 | 24.67% | 2.03 | 0.0263 | 0.76% | -0.3054 | 0.741 |

### PRO Anomalies
- **[medium] `sentisense_score_3std_deviation`:** PTC SentiSense Score is significantly above, 3.2 standard deviations above baseline (current: 48.08, baseline: 3.05)
- **[medium] `sentisense_score_3std_deviation`:** PTC SentiSense Score is significantly above, 3.2 standard deviations above baseline (current: 48.08, baseline: 3.01)
- **[medium] `volume_drop_anomaly`:** PTC shows unusual volume drop: 726.50K vs 1.58M average (0.5x normal), indicating decreased interest or consolidation phase

### SEC Item 1A Risk Diff (10-K 2026-11-20, mat=0.741)
- [MODIFIED] I. Risks Related to Our Products, Technology, and Competitive Position
- [MODIFIED] We have implemented and continue to implement measures intended to maintain the security and integrity of our products, source code and IT systems. The potential for a material security breach or syst
<!-- STAGE5_END -->
