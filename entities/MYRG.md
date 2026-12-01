---
ticker: MYRG
name: "MYR Group Inc."
pillar: ENERGY_MATERIALS
tier: EMERGING_EDGE
net_score: 70.28
quant_composite_score: 85.14
market_cap: 4225853700.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -14.45
s5_sv_pct: 61.9
s5_dtc: 2.03
s5_pc_vol: 0.333
s5_em_5d_pct: 8.04
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-01"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 047878306a01c33477b2d1a78909b190e8adc66e26fe64e62b4b6dd9257d0693
---

# MYR Group Inc. (MYRG)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 70.28 / 85.14 |
| Market Cap | $4.23B (Sweet Spot $2B-$80B: Yes) |
| Price | 271.41 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.943 / 0.201 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4960 / 0.7891 / 0.628 |
| Primary 0.45d Spread / OI / DTE | 55.37% / 6 / 45 |
| 25d Skew Norm / 5d Delta | 0.0498 / N/A |
| 25d Call Wing (Spread / OI) | 104.88% / 3.0 |
| 25d Put Wing (Spread / OI) | 100.61% / 28.0 |
| Risk Note |  | convexity_gate: spread 55.4%; OI 6 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (0.49%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[MTZ]], [[PRIM]], [[PWR]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -14.45 | 61.9% | 2.03 | 0.3333 | 8.04% | None | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MTZ]], [[PWR]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $357.00 sits 27% above current price $279.53 for MYRG (6 analysts)
- **[medium] `sentiment_price_divergence`:** MYRG sentiment reads bearish (-1.00) while the share price rose 3.0% on Nov 30
- **[medium] `options_skew_extreme`:** MYRG 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
