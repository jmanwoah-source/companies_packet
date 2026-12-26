---
ticker: MYRG
name: "MYR Group Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 70.78
quant_composite_score: 85.39
market_cap: 5002329600.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -9.54
s5_sv_pct: 70.98
s5_dtc: 4.24
s5_pc_vol: 0.0
s5_em_5d_pct: 6.53
s5_div: 0.015
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: f403a1bc7e50543ba0ee92aa73b520027ad18a0806c5f56328b780909fde6662
---

# MYR Group Inc. (MYRG)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 70.78 / 85.39 |
| Market Cap | $5.00B (Sweet Spot $2B-$80B: Yes) |
| Price | 321.28 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.933 / 0.182 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4621 / 0.5756 / 0.803 |
| Primary 0.45d Spread / OI / DTE | 41.69% / 0 / 57 |
| 25d Skew Norm / 5d Delta | 0.0028 / -0.2480 |
| 25d Call Wing (Spread / OI) | 70.45% / 0.0 |
| 25d Put Wing (Spread / OI) | 141.71% / 0.0 |
| Risk Note |  | convexity_gate: spread 41.7%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-24 (days: 60, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.57%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[MTZ]], [[PRIM]], [[PWR]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.54 | 70.98% | 4.24 | 0.0 | 6.53% | 0.0146 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[PWR]]

### PRO Anomalies
- **[medium] `short_interest_spike`:** Short interest in MYRG rose 20% to 792.11K shares (5.2% of float, ~3.1 days to cover)
- **[medium] `price_sentiment_divergence`:** MYRG price up 2.6% with significantly lower volume (0 vs 222.98K average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** MYRG price up 3.6% with significantly lower volume (0 vs 224.84K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
