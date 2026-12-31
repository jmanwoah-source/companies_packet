---
ticker: HUBB
name: "Hubbell Incorporated"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 50.76
quant_composite_score: 75.38
market_cap: 23502064700.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 6.43
s5_sv_pct: 53.28
s5_dtc: 5.55
s5_pc_vol: 0.072
s5_em_5d_pct: 4.26
s5_div: 0.046
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/energy_materials
- etf/grid
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
- signal/skew_extreme
wiki_state_hash: 391bd2c6b52c387938f1b886ce6cfa6b5617c3ac6308114554117ba97aa0c445
---

# Hubbell Incorporated (HUBB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 50.76 / 75.38 |
| Market Cap | $23.50B (Sweet Spot $2B-$80B: Yes) |
| Price | 444.82 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.755 / 0.280 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3792 / 0.3382 / 1.121 |
| Primary 0.45d Spread / OI / DTE | 21.65% / 1 / 50 |
| 25d Skew Norm / 5d Delta | 0.0530 / N/A |
| 25d Call Wing (Spread / OI) | 54.92% / 4.0 |
| 25d Put Wing (Spread / OI) | 52.51% / 0.0 |
| Risk Note |  | convexity_gate: spread 21.6%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 33, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: GRID (2.77%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ETN]], [[FPS]], [[NVT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 6.43 | 53.28% | 5.55 | 0.0721 | 4.26% | 0.046 | 0.0 |

### PRO Anomalies
- **[medium] `volume_drop_anomaly`:** HUBB shows unusual volume drop: 193.94K vs 407.09K average (0.5x normal), indicating decreased interest or consolidation phase
- **[high] `volume_drop_anomaly`:** HUBB shows unusual volume drop: 106.63K vs 429.37K average (0.2x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** HUBB price up 2.5% with lower than average volume (326.71K vs 458.41K average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
