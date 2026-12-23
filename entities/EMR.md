---
ticker: EMR
name: "Emerson Electric Co."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -12.8
quant_composite_score: 43.6
market_cap: 89169444000.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -7.79
s5_sv_pct: 44.36
s5_dtc: 3.77
s5_pc_vol: 0.674
s5_em_5d_pct: 3.85
s5_div: -0.033
s5_wc_mat: 0.123
s5_updated: "2026-12-23"
tags:
- pillar/energy_materials
- etf/grid
- etf/robo
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 92ec7220d88760aab6218b57b8058eb23653efb841060f0b987e7d3c1d8f6e13
---

# Emerson Electric Co. (EMR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -12.80 / 43.60 |
| Market Cap | $89.17B (Sweet Spot $2B-$80B: No) |
| Price | 162.54 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.553 / 0.662 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.2947 / 0.3738 / 0.788 |
| Primary 0.45d Spread / OI / DTE | 25.00% / 179 / 58 |
| 25d Skew Norm / 5d Delta | 0.2114 / 0.1022 |
| 25d Call Wing (Spread / OI) | 11.43% / 3998.0 |
| 25d Put Wing (Spread / OI) | 32.48% / 1.0 |
| Risk Note |  | convexity_gate: spread 25.0% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 41, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.73%), GRID (0.45%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ETN]], [[HON]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -7.79 | 44.36% | 3.77 | 0.6741 | 3.85% | -0.0329 | 0.123 |

### PRO Anomalies
- **[medium] `volume_drop_anomaly`:** EMR shows unusual volume drop: 1.57M vs 3.37M average (0.5x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** EMR price up 4.4% with significantly lower volume (0 vs 3.22M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** EMR price down 2.6% with significantly lower volume (0 vs 3.03M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
