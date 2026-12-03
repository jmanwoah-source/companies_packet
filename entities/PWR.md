---
ticker: PWR
name: "Quanta Services, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -27.23
quant_composite_score: 36.39
market_cap: 87483066200.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -1.75
s5_sv_pct: 36.34
s5_dtc: 1.76
s5_pc_vol: 0.757
s5_em_5d_pct: 7.36
s5_div: -0.068
s5_wc_mat: 0.0
s5_updated: "2026-12-03"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 75cfb74bb7fced2a332e73f57ee92a359de8faf1cb5eb7404d66eeb057c306ee
---

# Quanta Services, Inc. (PWR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -27.23 / 36.39 |
| Market Cap | $87.48B (Sweet Spot $2B-$80B: No) |
| Price | 580.60 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.375 / 0.613 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (8.86%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ETN]], [[MYRG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -1.75 | 36.34% | 1.76 | 0.7568 | 7.36% | -0.0677 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MTZ]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $769.78 sits 29% above current price $596.25 for PWR (30 analysts)
- **[medium] `options_skew_extreme`:** PWR 25-delta skew steepened to the 99th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** PWR price up 2.7% with lower than average volume (762.92K vs 1.38M average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
