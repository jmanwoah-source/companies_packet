---
ticker: PTC
name: "PTC Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -6.02
quant_composite_score: 46.99
market_cap: 21358131887.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 5.09
s5_sv_pct: 55.58
s5_dtc: 2.06
s5_pc_vol: 0.396
s5_em_5d_pct: 1.31
s5_div: -0.004
s5_wc_mat: 0.741
s5_updated: "2026-12-18"
tags:
- pillar/ai_infra
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 83d1c51a364ab6dadfb6666fac6002220e8280affb81d8ac900237e90307d834
---

# PTC Inc. (PTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -6.02 / 46.99 |
| Market Cap | $21.36B (Sweet Spot $2B-$80B: Yes) |
| Price | 195.90 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.461 / 0.512 |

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

- Earnings: 2027-02-03 (days: 43, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.99%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ADSK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.09 | 55.58% | 2.06 | 0.3958 | 1.31% | -0.0039 | 0.741 |

### PRO Anomalies
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on PTC surged to 18% of volume, well above its 20-day avg of 11%
- **[medium] `options_pc_ratio_extreme`:** PTC put/call volume ratio fell to the 3rd percentile of its 1-year range (0.00): call activity is unusually dominant relative to this stock's own history.
- **[medium] `options_skew_extreme`:** PTC 25-delta skew flattened to the 1st percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.

### SEC Item 1A Risk Diff (10-K 2026-11-20, mat=0.741)
- [MODIFIED] I. Risks Related to Our Products, Technology, and Competitive Position
- [MODIFIED] We have implemented and continue to implement measures intended to maintain the security and integrity of our products, source code and IT systems. The potential for a material security breach or syst
<!-- STAGE5_END -->
