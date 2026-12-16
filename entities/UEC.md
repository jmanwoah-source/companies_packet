---
ticker: UEC
name: "Uranium Energy Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -44.61
quant_composite_score: 27.7
market_cap: 2557218600.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 8.75
s5_sv_pct: 48.72
s5_dtc: 6.78
s5_pc_vol: 0.652
s5_em_5d_pct: 10.72
s5_div: -0.023
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/energy_materials
- etf/ura
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/skew_extreme
wiki_state_hash: 073bf7097a5378cfb8c4ecfdfb752dab04935b793214970a7cc5e65e9f0de4df
---

# Uranium Energy Corp. (UEC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -44.61 / 27.70 |
| Market Cap | $2.56B (Sweet Spot $2B-$80B: Yes) |
| Price | 5.16 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.297 / 0.705 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 30 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 63.64% / 1963.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-10 (days: -6, tag: CLEAN_WINDOW)
- Constituent ETFs: URA (3.45%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.75 | 48.72% | 6.78 | 0.6521 | 10.72% | -0.0228 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $13.14 was 154% above UEC's recorded price of $5.17 (11 analysts)
- **[medium] `options_skew_extreme`:** UEC 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** UEC price down 3.7% with lower than average volume (9.31M vs 13.00M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
