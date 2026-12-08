---
ticker: NVT
name: "nVent Electric plc"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 16.7
quant_composite_score: 58.35
market_cap: 18113526545.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.03
s5_sv_pct: 52.35
s5_dtc: 1.78
s5_pc_vol: 0.192
s5_em_5d_pct: 9.01
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-08"
tags:
- pillar/energy_materials
- etf/grid
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: df8a5502db774268795c79d3fb01caa84289884c7f6fa0ff87fe065ec69f89bf
---

# nVent Electric plc (NVT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 16.70 / 58.35 |
| Market Cap | $18.11B (Sweet Spot $2B-$80B: Yes) |
| Price | 112.09 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.631 / 0.488 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5359 / 0.7008 / 0.765 |
| Primary 0.45d Spread / OI / DTE | 23.62% / 112 / 38 |
| 25d Skew Norm / 5d Delta | 0.3290 / 0.1045 |
| 25d Call Wing (Spread / OI) | 34.78% / 420.0 |
| 25d Put Wing (Spread / OI) | 73.17% / 80.0 |
| Risk Note |  | convexity_gate: spread 23.6% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-05 (days: 59, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (2.33%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[FPS]], [[HUBB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.03 | 52.35% | 1.78 | 0.1918 | 9.01% | None | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[HUBB]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $189.89 was 73% above NVT's recorded price of $109.32 (18 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on NVT surged to 281% of volume, well above its 20-day avg of 16%
- **[medium] `price_sentiment_divergence`:** NVT price down 2.5% with significantly lower volume (0 vs 2.82M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
