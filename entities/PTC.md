---
ticker: PTC
name: "PTC Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -18.13
quant_composite_score: 40.93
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
s5_d30: 1.22
s5_sv_pct: 26.25
s5_dtc: 2.88
s5_pc_vol: null
s5_em_5d_pct: 0.96
s5_div: -0.104
s5_wc_mat: 0.741
s5_updated: "2026-12-25"
tags:
- pillar/ai_infra
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 7ff524c6ef42fe02dd77265c4182068364a2a9ca03831f27da88aca63e85f596
---

# PTC Inc. (PTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -18.13 / 40.93 |
| Market Cap | $21.47B (Sweet Spot $2B-$80B: Yes) |
| Price | 196.94 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.402 / 0.557 |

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

- Earnings: 2027-02-03 (days: 39, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.24%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ADSK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.22 | 26.25% | 2.88 | None | 0.96% | -0.1045 | 0.741 |

### PRO Anomalies
- **[high] `volume_drop_anomaly`:** PTC shows unusual volume drop: 286.12K vs 1.34M average (0.2x normal), indicating decreased interest or consolidation phase
- **[high] `volume_drop_anomaly`:** PTC shows unusual volume drop: 392.82K vs 1.40M average (0.3x normal), indicating decreased interest or consolidation phase
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on PTC surged to 18% of volume, well above its 20-day avg of 11%

### SEC Item 1A Risk Diff (10-K 2026-11-20, mat=0.741)
- [MODIFIED] I. Risks Related to Our Products, Technology, and Competitive Position
- [MODIFIED] We have implemented and continue to implement measures intended to maintain the security and integrity of our products, source code and IT systems. The potential for a material security breach or syst
<!-- STAGE5_END -->
