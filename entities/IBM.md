---
ticker: IBM
name: "International Business Machines Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 0.87
quant_composite_score: 50.44
market_cap: 255759141041.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 2.32
s5_sv_pct: 59.43
s5_dtc: 4.71
s5_pc_vol: 0.294
s5_em_5d_pct: 5.5
s5_div: -0.168
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/energy_materials
- etf/grid
- etf/qtum
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
wiki_state_hash: acabe586326ac61b89eb2551918b2aaa0ab6d4d336bffb473325d383e7afa703
---

# International Business Machines Corporation (IBM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 0.87 / 50.44 |
| Market Cap | $255.76B (Sweet Spot $2B-$80B: No) |
| Price | 270.61 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.659 / 0.651 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3787 / 0.4398 / 0.861 |
| Primary 0.45d Spread / OI / DTE | 20.87% / 9 / 46 |
| 25d Skew Norm / 5d Delta | 0.0187 / 0.1148 |
| 25d Call Wing (Spread / OI) | 17.82% / 27.0 |
| 25d Put Wing (Spread / OI) | 44.09% / 3.0 |
| Risk Note |  | convexity_gate: spread 20.9%; OI 9 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 51, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.32%), GRID (1.19%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 2.32 | 59.43% | 4.71 | 0.2937 | 5.5% | -0.1677 | 0.0 |

### PRO Anomalies
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on IBM surged to 24% of volume, well above its 20-day avg of 15%
- **[medium] `options_pc_ratio_extreme`:** IBM put/call volume ratio fell to the 2nd percentile of its 1-year range (0.18): call activity is unusually dominant relative to this stock's own history.
- **[high] `trending_stock_bullish`:** IBM is trending bullish with a 8.7% price move and positive sentiment shift
<!-- STAGE5_END -->
