---
ticker: MYRG
name: "MYR Group Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 62.93
quant_composite_score: 81.47
market_cap: 5002329600.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.45
s5_sv_pct: 67.28
s5_dtc: 4.24
s5_pc_vol: 0.5
s5_em_5d_pct: 6.53
s5_div: -0.032
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 38facb18f44cd4bb7e90b88d30c54359eea819413822d1ffbda0d91b606ee6fc
---

# MYR Group Inc. (MYRG)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 62.93 / 81.47 |
| Market Cap | $5.00B (Sweet Spot $2B-$80B: Yes) |
| Price | 321.28 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.871 / 0.242 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4672 / 0.5658 / 0.826 |
| Primary 0.45d Spread / OI / DTE | 92.68% / 0 / 52 |
| 25d Skew Norm / 5d Delta | 0.1177 / 0.1149 |
| 25d Call Wing (Spread / OI) | 117.81% / 2.0 |
| 25d Put Wing (Spread / OI) | 143.73% / 0.0 |
| Risk Note |  | convexity_gate: spread 92.7%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-24 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.57%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[MTZ]], [[PRIM]], [[PWR]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.45 | 67.28% | 4.24 | 0.5 | 6.53% | -0.0321 | 0.0 |

### PRO Anomalies
- **[medium] `short_interest_spike`:** Short interest in MYRG rose 20% to 792.11K shares (5.2% of float, ~3.1 days to cover)
- **[medium] `price_sentiment_divergence`:** MYRG price up 2.6% with significantly lower volume (0 vs 222.98K average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** MYRG price up 3.6% with significantly lower volume (0 vs 224.84K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
