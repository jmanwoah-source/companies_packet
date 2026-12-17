---
ticker: ENPH
name: "Enphase Energy, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 41.2
quant_composite_score: 70.6
market_cap: 2683327920.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 9.7
s5_sv_pct: 42.65
s5_dtc: 4.58
s5_pc_vol: 0.759
s5_em_5d_pct: 9.62
s5_div: 0.086
s5_wc_mat: 0.097
s5_updated: "2026-12-17"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 3c7bcf7308e2be3220b552ee40838215965ce402b1b4ff22c887fc388559a268
---

# Enphase Energy, Inc. (ENPH)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 41.20 / 70.60 |
| Market Cap | $2.68B (Sweet Spot $2B-$80B: Yes) |
| Price | 20.28 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.609 / 0.236 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6323 / 0.6325 / 1.000 |
| Primary 0.45d Spread / OI / DTE | 33.96% / 36 / 43 |
| 25d Skew Norm / 5d Delta | 0.0459 / N/A |
| 25d Call Wing (Spread / OI) | 144.26% / 45.0 |
| 25d Put Wing (Spread / OI) | 39.52% / 1.0 |
| Risk Note |  | convexity_gate: spread 34.0%; OI 36 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 47, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.30%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[BE]], [[SEDG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.7 | 42.65% | 4.58 | 0.7593 | 9.62% | 0.0856 | 0.097 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.26 was 85% above ENPH's recorded price of $20.57 (25 analysts)
- **[medium] `price_sentiment_divergence`:** ENPH price up 4.5% with significantly lower volume (0 vs 3.91M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** ENPH sentiment reads bullish (0.43) while the share price fell 1.5% on Dec 15
<!-- STAGE5_END -->
