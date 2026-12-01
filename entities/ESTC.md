---
ticker: ESTC
name: "Elastic N.V."
pillar: AI_INFRA
tier: EMERGING_EDGE
net_score: 42.48
quant_composite_score: 71.24
market_cap: 8908337594.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 13.56
s5_sv_pct: 71.39
s5_dtc: 2.63
s5_pc_vol: 0.932
s5_em_5d_pct: 8.04
s5_div: -0.102
s5_wc_mat: 0.0
s5_updated: "2026-11-29"
tags:
- pillar/ai_infra
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 4902d8ab7f51b13a1c2584559079308934f5cd74a3f5b99f7671543ff5d91be6
---

# Elastic N.V. (ESTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 42.48 / 71.24 |
| Market Cap | $8.91B (Sweet Spot $2B-$80B: Yes) |
| Price | 84.28 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.826 / 0.441 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5131 / 0.6004 / 0.855 |
| Primary 0.45d Spread / OI / DTE | 27.91% / 476 / 46 |
| 25d Skew Norm / 5d Delta | 0.1542 / N/A |
| 25d Call Wing (Spread / OI) | 26.87% / 534.0 |
| 25d Put Wing (Spread / OI) | 51.43% / 199.0 |
| Risk Note |  | convexity_gate: spread 27.9% |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-19 (days: -11, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: QTUM (2.06%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[MDB]], [[SNOW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 13.56 | 71.39% | 2.63 | 0.9324 | 8.04% | -0.1021 | 0.0 |

### PRO Anomalies
- **[medium] `volume_drop_anomaly`:** ESTC shows unusual volume drop: 888.77K vs 2.49M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `options_skew_extreme`:** ESTC 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `analyst_reaction`:** After the Nov 19 print (after close), 4 of 28 covering firms have moved so far: 2 lowered their target (Cantor Fitzgerald's Thomas Blakey to $75, RBC Capital's Matthew Hedberg to $105), 1 raised its target (DA Davidson's Lucky Schreiner to $85), 1 published a price target (Wedbush's Steven Wahrhaftig to $100). 24 firms have not published since.
<!-- STAGE5_END -->
