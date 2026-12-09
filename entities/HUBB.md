---
ticker: HUBB
name: "Hubbell Incorporated"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 26.74
quant_composite_score: 63.37
market_cap: 23397979750.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -14.45
s5_sv_pct: 74.06
s5_dtc: 4.14
s5_pc_vol: 260.4
s5_em_5d_pct: 4.88
s5_div: -0.124
s5_wc_mat: 0.0
s5_updated: "2026-12-09"
tags:
- pillar/energy_materials
- etf/grid
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: de256431a1b69383f4871250ebdb30566f26470b5d367071689db5ef0fb33433
---

# Hubbell Incorporated (HUBB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 26.74 / 63.37 |
| Market Cap | $23.40B (Sweet Spot $2B-$80B: Yes) |
| Price | 442.85 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.669 / 0.436 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3367 / 0.3945 / 0.853 |
| Primary 0.45d Spread / OI / DTE | 44.24% / 31 / 37 |
| 25d Skew Norm / 5d Delta | 0.1999 / N/A |
| 25d Call Wing (Spread / OI) | 104.76% / 130.0 |
| 25d Put Wing (Spread / OI) | 98.14% / 3.0 |
| Risk Note |  | convexity_gate: spread 44.2%; OI 31 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (2.67%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ETN]], [[FPS]], [[NVT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -14.45 | 74.06% | 4.14 | 260.4 | 4.88% | -0.1236 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ETN]]

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on HUBB surged to 339% of volume, well above its 20-day avg of 21%
- **[high] `options_pc_ratio_extreme`:** HUBB put/call volume ratio reached the 100th percentile of its 1-year range (260.40): put activity is unusually heavy relative to this stock's own history.
- **[medium] `sentiment_price_divergence`:** HUBB sentiment reads bullish (0.43) while the share price fell 0.9% on Dec 7
<!-- STAGE5_END -->
