---
ticker: EMR
name: "Emerson Electric Co."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -12.75
quant_composite_score: 43.62
market_cap: 90184354000.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 1.22
s5_sv_pct: 61.75
s5_dtc: 3.2
s5_pc_vol: 0.852
s5_em_5d_pct: 3.58
s5_div: -0.173
s5_wc_mat: 0.123
s5_updated: "2026-12-28"
tags:
- pillar/energy_materials
- etf/grid
- etf/robo
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 2625d938c914467bd5598e4a481376f5002db4bafdfeb904e00b9a5d212a0084
---

# Emerson Electric Co. (EMR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -12.75 / 43.62 |
| Market Cap | $90.18B (Sweet Spot $2B-$80B: No) |
| Price | 164.39 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.543 / 0.652 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.2998 / 0.3754 / 0.799 |
| Primary 0.45d Spread / OI / DTE | 19.82% / 190 / 53 |
| 25d Skew Norm / 5d Delta | 0.2468 / 0.0354 |
| 25d Call Wing (Spread / OI) | 91.89% / 14.0 |
| 25d Put Wing (Spread / OI) | 52.90% / 0.0 |
| Risk Note |  | convexity_gate: spread 19.8% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 36, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.42%), GRID (0.43%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ETN]], [[HON]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.22 | 61.75% | 3.2 | 0.8524 | 3.58% | -0.1726 | 0.123 |

### PRO Anomalies
- **[high] `volume_drop_anomaly`:** EMR shows unusual volume drop: 795.39K vs 3.23M average (0.2x normal), indicating decreased interest or consolidation phase
- **[medium] `volume_drop_anomaly`:** EMR shows unusual volume drop: 1.57M vs 3.37M average (0.5x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** EMR price up 4.4% with significantly lower volume (0 vs 3.22M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
