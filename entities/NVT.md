---
ticker: NVT
name: "nVent Electric plc"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 18.04
quant_composite_score: 59.02
market_cap: 18113526545.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.18
s5_sv_pct: 47.01
s5_dtc: 2.26
s5_pc_vol: 0.576
s5_em_5d_pct: 8.94
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-10"
tags:
- pillar/energy_materials
- etf/grid
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 532712e0ab56052da167b88261a1a7b6e545a0a53f5c74d32763ab51f187f222
---

# nVent Electric plc (NVT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 18.04 / 59.02 |
| Market Cap | $18.11B (Sweet Spot $2B-$80B: Yes) |
| Price | 112.09 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.530 / 0.375 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6601 / 0.6602 / 1.000 |
| Primary 0.45d Spread / OI / DTE | 19.26% / 109 / 36 |
| 25d Skew Norm / 5d Delta | 0.0052 / N/A |
| 25d Call Wing (Spread / OI) | 57.14% / 423.0 |
| 25d Put Wing (Spread / OI) | 75.32% / 80.0 |
| Risk Note |  | convexity_gate: spread 19.3% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-05 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (2.33%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[FPS]], [[HUBB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.18 | 47.01% | 2.26 | 0.576 | 8.94% | None | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[HUBB]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $188.72 was 65% above NVT's recorded price of $113.90 (18 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on NVT surged to 144% of volume, well above its 20-day avg of 17%
- **[medium] `price_sentiment_divergence`:** NVT price up 4.2% with significantly lower volume (0 vs 2.61M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
