---
ticker: DELL
name: "Dell Technologies Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -5.7
quant_composite_score: 47.15
market_cap: 201527197512.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 48.22
s5_sv_pct: 54.7
s5_dtc: 1.19
s5_pc_vol: 0.645
s5_em_5d_pct: 9.76
s5_div: -0.097
s5_wc_mat: 0.0
s5_updated: "2026-12-03"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 7b0dda878cf95e1e509349f99852726c8b39404480791482c7d3802dc2e1126b
---

# Dell Technologies Inc. (DELL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -5.70 / 47.15 |
| Market Cap | $201.53B (Sweet Spot $2B-$80B: No) |
| Price | 316.96 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.616 / 0.664 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6656 / 1.3526 / 0.492 |
| Primary 0.45d Spread / OI / DTE | 13.26% / 0 / 50 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 23.67% / 0.0 |
| Risk Note |  | convexity_gate: OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-24 (days: -9, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[HPE]], [[NTAP]], [[SMCI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 48.22 | 54.7% | 1.19 | 0.6449 | 9.76% | -0.097 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $476.16 sat 33% above DELL's price of $357.15 when this signal was computed (25 analysts)
- **[high] `analyst_rating_acceleration`:** 6 analyst rating actions on DELL in the last 7 days (reiterating only)
- **[medium] `options_skew_extreme`:** DELL 25-delta skew steepened to the 97th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
