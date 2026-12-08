---
ticker: ENPH
name: "Enphase Energy, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 27.51
quant_composite_score: 63.75
market_cap: 2895030320.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -41.35
s5_sv_pct: 42.48
s5_dtc: 3.59
s5_pc_vol: 1.242
s5_em_5d_pct: 9.76
s5_div: 0.206
s5_wc_mat: 0.097
s5_updated: "2026-12-08"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: db34640bcded32305290b04abc8cad5e35075cb1a19c88fba1e290e4d7d18564
---

# Enphase Energy, Inc. (ENPH)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 27.51 / 63.75 |
| Market Cap | $2.90B (Sweet Spot $2B-$80B: Yes) |
| Price | 21.88 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.597 / 0.357 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7491 / 0.6941 / 1.079 |
| Primary 0.45d Spread / OI / DTE | 34.59% / 957 / 38 |
| 25d Skew Norm / 5d Delta | -0.0069 / 0.0639 |
| 25d Call Wing (Spread / OI) | 38.71% / 2685.0 |
| 25d Put Wing (Spread / OI) | 23.42% / 1480.0 |
| Risk Note |  | convexity_gate: spread 34.6% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.32%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[BE]], [[SEDG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -41.35 | 42.48% | 3.59 | 1.2425 | 9.76% | 0.2064 | 0.097 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SEDG]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.46 was 82% above ENPH's recorded price of $21.13 (25 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ENPH surged to 110% of volume, well above its 20-day avg of 15%
- **[medium] `price_sentiment_divergence`:** ENPH price down 3.4% with lower than average volume (2.89M vs 5.14M average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
