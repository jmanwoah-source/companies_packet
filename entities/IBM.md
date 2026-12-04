---
ticker: IBM
name: "International Business Machines Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 20.91
quant_composite_score: 60.46
market_cap: 234465569304.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -1.01
s5_sv_pct: 60.84
s5_dtc: 4.71
s5_pc_vol: 0.183
s5_em_5d_pct: 5.23
s5_div: -0.168
s5_wc_mat: 0.0
s5_updated: "2026-12-04"
tags:
- pillar/energy_materials
- etf/grid
- etf/qtum
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 8c552081b1bc56ceab33df1853634d6507f867facdaad7ff5c608a3fdb40624f
---

# International Business Machines Corporation (IBM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 20.91 / 60.46 |
| Market Cap | $234.47B (Sweet Spot $2B-$80B: No) |
| Price | 248.08 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.757 / 0.576 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3749 / 0.4494 / 0.834 |
| Primary 0.45d Spread / OI / DTE | 24.94% / 12 / 49 |
| 25d Skew Norm / 5d Delta | -0.0413 / -0.1411 |
| 25d Call Wing (Spread / OI) | 52.36% / 26.0 |
| 25d Put Wing (Spread / OI) | 57.96% / 0.0 |
| Risk Note |  | convexity_gate: spread 24.9%; OI 12 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 54, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.35%), GRID (1.17%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -1.01 | 60.84% | 4.71 | 0.1826 | 5.23% | -0.1678 | 0.0 |

### PRO Anomalies
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on IBM surged to 24% of volume, well above its 20-day avg of 15%
- **[medium] `options_pc_ratio_extreme`:** IBM put/call volume ratio fell to the 2nd percentile of its 1-year range (0.18): call activity is unusually dominant relative to this stock's own history.
- **[high] `trending_stock_bullish`:** IBM is trending bullish with a 8.7% price move and positive sentiment shift
<!-- STAGE5_END -->
