---
ticker: BDC
name: "Belden Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -73.87
quant_composite_score: 13.06
market_cap: 4385847000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -5.24
s5_sv_pct: 56.59
s5_dtc: 7.77
s5_pc_vol: 0.036
s5_em_5d_pct: 7.15
s5_div: -0.583
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: b7f76f6a74729b31a50b948ba1379126188abfe2524f5eba57b4861b88797e13
---

# Belden Inc. (BDC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -73.87 / 13.06 |
| Market Cap | $4.39B (Sweet Spot $2B-$80B: Yes) |
| Price | 112.17 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.205 / 1.010 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5037 / 0.7164 / 0.703 |
| Primary 0.45d Spread / OI / DTE | 65.22% / 0 / 38 |
| 25d Skew Norm / 5d Delta | 0.1612 / -0.0159 |
| 25d Call Wing (Spread / OI) | 50.00% / 8.0 |
| 25d Put Wing (Spread / OI) | 68.80% / 1.0 |
| Risk Note |  | convexity_gate: spread 65.2%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (0.01%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -5.24 | 56.59% | 7.77 | 0.0365 | 7.15% | -0.5833 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $145.00 was 40% above BDC's recorded price of $103.47 (6 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on BDC surged to 144% of volume, well above its 20-day avg of 22%
- **[medium] `price_sentiment_divergence`:** BDC price down 7.8% with significantly lower volume (0 vs 410.24K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
