---
ticker: ENPH
name: "Enphase Energy, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 34.84
quant_composite_score: 67.42
market_cap: 2879152640.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 13.5
s5_sv_pct: 30.42
s5_dtc: 7.7
s5_pc_vol: 0.371
s5_em_5d_pct: 8.73
s5_div: 0.07
s5_wc_mat: 0.097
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
wiki_state_hash: 9868a7b1c59ff9b0c255f67d5ae39bb8044e0c7fbb688ce8739c1385bd954059
---

# Enphase Energy, Inc. (ENPH)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 34.84 / 67.42 |
| Market Cap | $2.88B (Sweet Spot $2B-$80B: Yes) |
| Price | 21.76 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.506 / 0.197 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.7060 / 0.4356 / 1.621 |
| Primary 0.45d Spread / OI / DTE | 74.07% / 3483 / 52 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 40.64% / 2119.0 |
| Risk Note |  | convexity_gate: spread 74.1% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 35, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: GRID (0.33%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[BE]], [[SEDG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 13.5 | 30.42% | 7.7 | 0.3711 | 8.73% | 0.0695 | 0.097 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.06 was 69% above ENPH's recorded price of $22.45 (25 analysts)
- **[medium] `price_sentiment_divergence`:** ENPH price up 3.2% with significantly lower volume (0 vs 4.37M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** ENPH price up 4.8% with significantly lower volume (0 vs 3.98M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
