---
ticker: EMR
name: "Emerson Electric Co."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -20.97
quant_composite_score: 39.52
market_cap: 89169444000.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -6.15
s5_sv_pct: 50.58
s5_dtc: 3.77
s5_pc_vol: 0.35
s5_em_5d_pct: 3.65
s5_div: -0.066
s5_wc_mat: 0.123
s5_updated: "2026-12-24"
tags:
- pillar/energy_materials
- etf/grid
- etf/robo
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 6b5bc8d88853a52563c99a41ed66d7335cd0b9ad15981158a924b6810de031a0
---

# Emerson Electric Co. (EMR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -20.97 / 39.52 |
| Market Cap | $89.17B (Sweet Spot $2B-$80B: No) |
| Price | 162.54 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.505 / 0.686 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.2993 / 0.3753 / 0.798 |
| Primary 0.45d Spread / OI / DTE | 19.47% / 190 / 57 |
| 25d Skew Norm / 5d Delta | 0.1801 / 0.0709 |
| 25d Call Wing (Spread / OI) | 33.33% / 13.0 |
| 25d Put Wing (Spread / OI) | 31.58% / 2.0 |
| Risk Note |  | convexity_gate: spread 19.5% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 40, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.73%), GRID (0.45%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ETN]], [[HON]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -6.15 | 50.58% | 3.77 | 0.3501 | 3.65% | -0.0663 | 0.123 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ETN]]

### PRO Anomalies
- **[medium] `volume_drop_anomaly`:** EMR shows unusual volume drop: 1.57M vs 3.37M average (0.5x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** EMR price up 4.4% with significantly lower volume (0 vs 3.22M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** EMR price down 2.6% with significantly lower volume (0 vs 3.03M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
