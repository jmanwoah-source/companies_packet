---
ticker: HUBB
name: "Hubbell Incorporated"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 34.18
quant_composite_score: 67.09
market_cap: 23502064700.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 8.03
s5_sv_pct: 59.57
s5_dtc: 5.55
s5_pc_vol: 5.0
s5_em_5d_pct: 3.92
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-28"
tags:
- pillar/energy_materials
- etf/grid
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 221840787ad6bc1aee0e8b0ceb63c1f25b55bdc40cd75a7a49811de8acb91886
---

# Hubbell Incorporated (HUBB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 34.18 / 67.09 |
| Market Cap | $23.50B (Sweet Spot $2B-$80B: Yes) |
| Price | 444.82 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.637 / 0.334 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3554 / 0.3519 / 1.010 |
| Primary 0.45d Spread / OI / DTE | 29.46% / 0 / 53 |
| 25d Skew Norm / 5d Delta | 0.1708 / -0.0305 |
| 25d Call Wing (Spread / OI) | 87.06% / 1.0 |
| 25d Put Wing (Spread / OI) | 48.80% / 0.0 |
| Risk Note |  | convexity_gate: spread 29.5%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 36, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (2.77%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ETN]], [[FPS]], [[NVT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.03 | 59.57% | 5.55 | 5.0 | 3.92% | None | 0.0 |

### PRO Anomalies
- **[high] `volume_drop_anomaly`:** HUBB shows unusual volume drop: 106.63K vs 429.37K average (0.2x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** HUBB price up 2.5% with lower than average volume (326.71K vs 458.41K average, 0.7x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** HUBB sentiment reads bullish (0.40) while the share price fell 1.8% on Dec 22
<!-- STAGE5_END -->
