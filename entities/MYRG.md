---
ticker: MYRG
name: "MYR Group Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 81.5
quant_composite_score: 90.75
market_cap: 4579448400.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 4.01
s5_sv_pct: 73.5
s5_dtc: 2.03
s5_pc_vol: 9.0
s5_em_5d_pct: 7.29
s5_div: 0.817
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 2805df49727032204206436801452ebc956c5103d4d7b7a51581545d6b6e28ff
---

# MYR Group Inc. (MYRG)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 81.50 / 90.75 |
| Market Cap | $4.58B (Sweet Spot $2B-$80B: Yes) |
| Price | 294.12 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.179 / 0.208 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5484 / 0.6895 / 0.795 |
| Primary 0.45d Spread / OI / DTE | 29.11% / 2 / 39 |
| 25d Skew Norm / 5d Delta | 0.1213 / 0.0715 |
| 25d Call Wing (Spread / OI) | 140.74% / 4.0 |
| 25d Put Wing (Spread / OI) | 55.56% / 5.0 |
| Risk Note |  | convexity_gate: spread 29.1%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (0.52%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[MTZ]], [[PRIM]], [[PWR]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 73.5% | 2.03 | 9.0 | 7.29% | 0.8167 | 0.0 |

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** MYRG put/call volume ratio reached the 97th percentile of its 1-year range (9.00): put activity is unusually heavy relative to this stock's own history.
- **[medium] `sentiment_price_divergence`:** MYRG sentiment reads bullish (1.00) while the share price fell 3.9% on Dec 6
- **[medium] `options_pc_ratio_extreme`:** MYRG put/call volume ratio reached the 97th percentile of its 1-year range (9.00): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
