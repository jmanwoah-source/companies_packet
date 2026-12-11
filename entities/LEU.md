---
ticker: LEU
name: "Centrus Energy Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -54.0
quant_composite_score: 23.0
market_cap: 1661583200.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -11.19
s5_sv_pct: 53.71
s5_dtc: 9.33
s5_pc_vol: 0.988
s5_em_5d_pct: 13.06
s5_div: 0.253
s5_wc_mat: 0.0
s5_updated: "2026-12-11"
tags:
- pillar/energy_materials
- etf/ura
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 9c698932843c427764798ce61c8d1203bbb870ca8d1c083fb43f629fc736ccf9
---

# Centrus Energy Corp. (LEU)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -54.00 / 23.00 |
| Market Cap | $1.66B (Sweet Spot $2B-$80B: No) |
| Price | 83.50 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.248 / 0.761 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.9013 / 0.8302 / 1.086 |
| Primary 0.45d Spread / OI / DTE | 19.05% / 67 / 35 |
| 25d Skew Norm / 5d Delta | 0.1400 / N/A |
| 25d Call Wing (Spread / OI) | 40.00% / 220.0 |
| 25d Put Wing (Spread / OI) | 38.89% / 89.0 |
| Risk Note |  | convexity_gate: spread 19.0%; OI 67 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: URA (2.24%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -11.19 | 53.71% | 9.33 | 0.9876 | 13.06% | 0.2528 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $170.95 was 130% above LEU's recorded price of $74.25 (20 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on LEU surged to 38% of volume, well above its 20-day avg of 20%
- **[medium] `price_sentiment_divergence`:** LEU price down 7.2% with lower than average volume (673.96K vs 851.10K average, 0.8x), weak move that may not be sustainable
<!-- STAGE5_END -->
