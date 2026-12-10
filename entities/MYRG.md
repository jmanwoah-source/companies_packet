---
ticker: MYRG
name: "MYR Group Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 55.71
quant_composite_score: 77.85
market_cap: 4579448400.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 66.58
s5_dtc: 3.11
s5_pc_vol: 3.333
s5_em_5d_pct: 7.77
s5_div: 0.8
s5_wc_mat: 0.0
s5_updated: "2026-12-10"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 3da35827806be27baae2ff4c192ee9ce457cacb225c7e94257c02dea172fe5ca
---

# MYR Group Inc. (MYRG)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 55.71 / 77.85 |
| Market Cap | $4.58B (Sweet Spot $2B-$80B: Yes) |
| Price | 294.12 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.750 / 0.216 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5921 / 0.6721 / 0.881 |
| Primary 0.45d Spread / OI / DTE | 89.31% / 3 / 36 |
| 25d Skew Norm / 5d Delta | 0.0730 / N/A |
| 25d Call Wing (Spread / OI) | 133.60% / 7.0 |
| 25d Put Wing (Spread / OI) | 140.20% / 1.0 |
| Risk Note |  | convexity_gate: spread 89.3%; OI 3 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (0.52%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[MTZ]], [[PRIM]], [[PWR]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 66.58% | 3.11 | 3.3333 | 7.77% | 0.8 | 0.0 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on MYRG surged to 231% of volume, well above its 20-day avg of 20%
- **[medium] `short_interest_spike`:** Short interest in MYRG rose 20% to 792.11K shares (5.2% of float, ~3.1 days to cover)
- **[medium] `price_sentiment_divergence`:** MYRG price up 4.6% with significantly lower volume (0 vs 242.38K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
