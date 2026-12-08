---
ticker: EMR
name: "Emerson Electric Co."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -12.7
quant_composite_score: 43.65
market_cap: 91605228000.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -32.11
s5_sv_pct: 36.46
s5_dtc: 3.32
s5_pc_vol: 0.419
s5_em_5d_pct: 4.54
s5_div: -0.106
s5_wc_mat: 0.123
s5_updated: "2026-12-08"
tags:
- pillar/energy_materials
- etf/grid
- etf/robo
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 5aa2f96df6b69cfeab0f1294044fb6c47ba1f013141f84e55e1d8d11d2f3909e
---

# Emerson Electric Co. (EMR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -12.70 / 43.65 |
| Market Cap | $91.61B (Sweet Spot $2B-$80B: No) |
| Price | 166.98 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.541 / 0.650 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3442 / 0.4110 / 0.837 |
| Primary 0.45d Spread / OI / DTE | 40.00% / 2786 / 38 |
| 25d Skew Norm / 5d Delta | 0.0113 / 0.0589 |
| 25d Call Wing (Spread / OI) | 82.35% / 1567.0 |
| 25d Put Wing (Spread / OI) | 20.22% / 642.0 |
| Risk Note |  | convexity_gate: spread 40.0% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.81%), GRID (0.46%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ETN]], [[HON]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -32.11 | 36.46% | 3.32 | 0.419 | 4.54% | -0.1058 | 0.123 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on EMR surged to 102% of volume, well above its 20-day avg of 17%
- **[medium] `sentiment_price_divergence`:** EMR sentiment reads bullish (0.38) while the share price fell 1.2% on Dec 7
- **[medium] `price_sentiment_divergence`:** EMR price down 2.3% with significantly lower volume (0 vs 2.84M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
