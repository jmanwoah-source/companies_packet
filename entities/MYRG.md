---
ticker: MYRG
name: "MYR Group Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 66.67
quant_composite_score: 83.34
market_cap: 5002329600.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 79.38
s5_dtc: 4.24
s5_pc_vol: 2.0
s5_em_5d_pct: 6.81
s5_div: -0.03
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: c5ed447cec29edb36b640b0014c72520327a1b6694e2c7ae20d14dd7c8e6a7de
---

# MYR Group Inc. (MYRG)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 66.67 / 83.34 |
| Market Cap | $5.00B (Sweet Spot $2B-$80B: Yes) |
| Price | 321.28 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.835 / 0.151 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4889 / 0.5033 / 0.971 |
| Primary 0.45d Spread / OI / DTE | 82.35% / 0 / 50 |
| 25d Skew Norm / 5d Delta | 0.0470 / N/A |
| 25d Call Wing (Spread / OI) | 186.67% / 2.0 |
| 25d Put Wing (Spread / OI) | 143.89% / 0.0 |
| Risk Note |  | convexity_gate: spread 82.4%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-24 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.57%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[MTZ]], [[PRIM]], [[PWR]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 79.38% | 4.24 | 2.0 | 6.81% | -0.0298 | 0.0 |

### PRO Anomalies
- **[medium] `short_interest_spike`:** Short interest in MYRG rose 20% to 792.11K shares (5.2% of float, ~3.1 days to cover)
- **[medium] `price_sentiment_divergence`:** MYRG price up 2.6% with significantly lower volume (0 vs 222.98K average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** MYRG price up 3.6% with significantly lower volume (0 vs 224.84K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
