---
ticker: EMR
name: "Emerson Electric Co."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -19.73
quant_composite_score: 40.13
market_cap: 84692868000.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.14
s5_sv_pct: 36.74
s5_dtc: 3.77
s5_pc_vol: 0.374
s5_em_5d_pct: 4.74
s5_div: -0.024
s5_wc_mat: 0.123
s5_updated: "2026-12-11"
tags:
- pillar/energy_materials
- etf/grid
- etf/robo
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 2fb792430ebfd0dee3efae87d4b921c94431bc28f7f527539aff81a7ab115a28
---

# Emerson Electric Co. (EMR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -19.73 / 40.13 |
| Market Cap | $84.69B (Sweet Spot $2B-$80B: No) |
| Price | 154.38 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.510 / 0.680 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3185 / 0.4220 / 0.755 |
| Primary 0.45d Spread / OI / DTE | 107.69% / 582 / 35 |
| 25d Skew Norm / 5d Delta | 0.1068 / 0.0531 |
| 25d Call Wing (Spread / OI) | 187.37% / 2750.0 |
| 25d Put Wing (Spread / OI) | 158.88% / 454.0 |
| Risk Note |  | convexity_gate: spread 107.7% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 52, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.73%), GRID (0.45%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ETN]], [[HON]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.14 | 36.74% | 3.77 | 0.3743 | 4.74% | -0.0238 | 0.123 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** EMR price down 5.3% with significantly lower volume (0 vs 3.01M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** EMR sentiment reads bullish (0.22) while the share price fell 5.3% on Dec 9
- **[high] `short_volume_ratio_spike`:** Short selling pressure on EMR surged to 151% of volume, well above its 20-day avg of 16%
<!-- STAGE5_END -->
