---
ticker: PLAB
name: "Photronics, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 55.23
quant_composite_score: 77.61
market_cap: 1117575258.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 37.86
s5_sv_pct: 52.6
s5_dtc: 2.58
s5_pc_vol: 0.173
s5_em_5d_pct: 6.87
s5_div: null
s5_wc_mat: 0.308
s5_updated: "2026-12-29"
tags:
- pillar/semi_subsystems
- mcap/small
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
- signal/skew_extreme
wiki_state_hash: 92578ba6b445ef32ccdc5a30b8b6bc91f8c9f6ca824ad00b2a0e4a6509c233f4
---

# Photronics, Inc. (PLAB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 55.23 / 77.61 |
| Market Cap | $1.12B (Sweet Spot $2B-$80B: No) |
| Price | 19.02 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.826 / 0.297 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4811 / 1.0434 / 0.461 |
| Primary 0.45d Spread / OI / DTE | 44.44% / 27 / 52 |
| 25d Skew Norm / 5d Delta | 0.1409 / 0.1209 |
| 25d Call Wing (Spread / OI) | 58.82% / 7.0 |
| 25d Put Wing (Spread / OI) | 85.71% / 120.0 |
| Risk Note |  | convexity_gate: spread 44.4%; OI 27 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-24 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 37.86 | 52.6% | 2.58 | 0.1729 | 6.87% | None | 0.308 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $28.00 was 40% above PLAB's recorded price of $19.86 (3 analysts)
- **[medium] `short_interest_spike`:** Short interest in PLAB rose 37% to 6.14M shares (10.8% of float, ~2.6 days to cover)
- **[medium] `sentisense_score_3std_deviation`:** PLAB SentiSense Score is significantly above, 3.6 standard deviations above baseline (current: 37.86, baseline: -4.73)
<!-- STAGE5_END -->
