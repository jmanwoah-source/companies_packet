---
ticker: MTZ
name: "MasTec, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -25.27
quant_composite_score: 37.36
market_cap: 14540013885.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 5.53
s5_sv_pct: 50.43
s5_dtc: 2.31
s5_pc_vol: 0.728
s5_em_5d_pct: 9.07
s5_div: 0.497
s5_wc_mat: null
s5_updated: "2026-12-08"
tags:
- pillar/energy_materials
- etf/grid
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 45f4fbd96580282eb338c98bc59a6460437474f46351b44becd8933d07b56bfb
---

# MasTec, Inc. (MTZ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -25.27 / 37.36 |
| Market Cap | $14.54B (Sweet Spot $2B-$80B: Yes) |
| Price | 181.06 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.473 / 0.693 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6662 / 0.9786 / 0.681 |
| Primary 0.45d Spread / OI / DTE | 21.82% / 56 / 38 |
| 25d Skew Norm / 5d Delta | 0.0839 / -0.0940 |
| 25d Call Wing (Spread / OI) | 41.76% / 179.0 |
| 25d Put Wing (Spread / OI) | 13.51% / 308.0 |
| Risk Note |  | convexity_gate: spread 21.8%; OI 56 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (0.06%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[MYRG]], [[PRIM]], [[PWR]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.53 | 50.43% | 2.31 | 0.7279 | 9.07% | 0.4974 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $298.86 was 75% above MTZ's recorded price of $170.13 (22 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on MTZ surged to 219% of volume, well above its 20-day avg of 23%
- **[medium] `price_sentiment_divergence`:** MTZ price down 6.0% with lower than average volume (1.31M vs 1.74M average, 0.8x), weak move that may not be sustainable
<!-- STAGE5_END -->
