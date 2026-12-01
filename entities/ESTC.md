---
ticker: ESTC
name: "Elastic N.V."
pillar: AI_INFRA
tier: EMERGING_EDGE
net_score: 53.65
quant_composite_score: 76.83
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
s5_d30: 29.0
s5_sv_pct: 62.11
s5_dtc: 2.63
s5_pc_vol: 0.286
s5_em_5d_pct: 7.63
s5_div: -0.018
s5_wc_mat: 0.0
s5_updated: "2026-12-01"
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
wiki_state_hash: 50505584293e319531e5b763d00f9bc3ab07e5b733b0383768fc947ee32e2162
---

# Elastic N.V. (ESTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 53.65 / 76.83 |
| Market Cap | $8.91B (Sweet Spot $2B-$80B: Yes) |
| Price | 84.28 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.902 / 0.392 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4459 / 0.6580 / 0.678 |
| Primary 0.45d Spread / OI / DTE | 43.48% / 117 / 45 |
| 25d Skew Norm / 5d Delta | 0.0022 / N/A |
| 25d Call Wing (Spread / OI) | 55.00% / 163.0 |
| 25d Put Wing (Spread / OI) | 77.65% / 203.0 |
| Risk Note |  | convexity_gate: spread 43.5% |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-19 (days: -12, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: QTUM (2.06%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[MDB]], [[SNOW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 29.0 | 62.11% | 2.63 | 0.2857 | 7.63% | -0.0176 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_reaction`:** After the Nov 19 print (after close), 4 of 28 covering firms moved in the five sessions that followed: 2 lowered their target (Cantor Fitzgerald's Thomas Blakey to $75, RBC Capital's Matthew Hedberg to $105), 1 raised its target (DA Davidson's Lucky Schreiner to $85), 1 published a price target (Wedbush's Steven Wahrhaftig to $100). 24 firms have not published since.
- **[medium] `volume_drop_anomaly`:** ESTC shows unusual volume drop: 888.77K vs 2.49M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `options_skew_extreme`:** ESTC 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
