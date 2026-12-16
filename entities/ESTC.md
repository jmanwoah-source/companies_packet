---
ticker: ESTC
name: "Elastic N.V."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 50.97
quant_composite_score: 75.49
market_cap: 8138846254.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 16.73
s5_sv_pct: 52.76
s5_dtc: 1.51
s5_pc_vol: 0.439
s5_em_5d_pct: 7.08
s5_div: 0.032
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/ai_infra
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: bf92854eac1b1d47d0c50c6bc9525d93232ce9d7fe44af308caa881845880892
---

# Elastic N.V. (ESTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 50.97 / 75.49 |
| Market Cap | $8.14B (Sweet Spot $2B-$80B: Yes) |
| Price | 77.00 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.849 / 0.371 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5069 / 0.6319 / 0.802 |
| Primary 0.45d Spread / OI / DTE | 19.78% / 269 / 30 |
| 25d Skew Norm / 5d Delta | 0.1641 / 0.1937 |
| 25d Call Wing (Spread / OI) | 102.22% / 469.0 |
| 25d Put Wing (Spread / OI) | 25.45% / 325.0 |
| Risk Note |  | convexity_gate: spread 19.8% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (1.84%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[MDB]], [[SNOW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 16.73 | 52.76% | 1.51 | 0.4391 | 7.08% | 0.0321 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $101.96 was 32% above ESTC's recorded price of $77.07 (26 analysts)
- **[medium] `options_pc_ratio_extreme`:** ESTC put/call volume ratio reached the 96th percentile of its 1-year range (2.19): put activity is unusually heavy relative to this stock's own history.
- **[medium] `options_pc_ratio_extreme`:** ESTC put/call volume ratio reached the 96th percentile of its 1-year range (2.19): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
