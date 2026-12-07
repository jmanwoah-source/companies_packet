---
ticker: ARXS
name: "Arxis, Inc. Class A Common Stock"
pillar: DEFENSE
tier: NEUTRAL
net_score: -8.69
quant_composite_score: 45.66
market_cap: 23956931071.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 38.73
s5_sv_pct: 42.62
s5_dtc: 8.02
s5_pc_vol: 1.146
s5_em_5d_pct: 7.29
s5_div: -0.311
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
wiki_state_hash: 3e0443e009adce81f0d11a533f73cc920b1b89cb0ec7e5800598f48666d7b239
---

# Arxis, Inc. Class A Common Stock (ARXS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -8.69 / 45.66 |
| Market Cap | $23.96B (Sweet Spot $2B-$80B: Yes) |
| Price | 55.66 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.559 / 0.633 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5314 / 0.5999 / 0.886 |
| Primary 0.45d Spread / OI / DTE | 113.04% / 21 / 39 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: spread 113.0%; OI 21 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 51, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[HWM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 38.73 | 42.62% | 8.02 | 1.1463 | 7.29% | -0.3111 | None |

### PRO Anomalies
- **[medium] `sentisense_score_3std_deviation`:** ARXS SentiSense Score is significantly above, 3.3 standard deviations above baseline (current: 18.64, baseline: -0.71)
- **[high] `company_kpi_trend`:** ARXS: Adjusted EBITDA up 66.8% year over year, Q3 2025 to Q3 2026 (favorable)
- **[high] `company_kpi_trend`:** ARXS: Electronic Components Adjusted EBITDA up 70.5% year over year, Q3 2025 to Q3 2026 (favorable)
<!-- STAGE5_END -->
