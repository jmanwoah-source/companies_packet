---
ticker: BDC
name: "Belden Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -68.29
quant_composite_score: 15.86
market_cap: 4385847000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 20.03
s5_sv_pct: 49.87
s5_dtc: 9.96
s5_pc_vol: 0.027
s5_em_5d_pct: 7.01
s5_div: -0.7
s5_wc_mat: 0.0
s5_updated: "2026-12-10"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 71565bf0aab4a136f9ebfd5113a45c7758219e82e971950efb3c461046a8510b
---

# Belden Inc. (BDC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -68.29 / 15.86 |
| Market Cap | $4.39B (Sweet Spot $2B-$80B: Yes) |
| Price | 112.17 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.261 / 0.970 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5385 / 0.6454 / 0.834 |
| Primary 0.45d Spread / OI / DTE | 59.26% / 0 / 36 |
| 25d Skew Norm / 5d Delta | -0.0358 / N/A |
| 25d Call Wing (Spread / OI) | 142.86% / 1.0 |
| 25d Put Wing (Spread / OI) | 71.26% / 2.0 |
| Risk Note |  | convexity_gate: spread 59.3%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (0.01%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 20.03 | 49.87% | 9.96 | 0.0267 | 7.01% | -0.7 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $145.00 was 35% above BDC's recorded price of $107.15 (6 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on BDC surged to 301% of volume, well above its 20-day avg of 20%
- **[medium] `price_sentiment_divergence`:** BDC price up 2.8% with significantly lower volume (0 vs 427.97K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
