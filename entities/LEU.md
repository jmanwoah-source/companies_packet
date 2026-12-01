---
ticker: LEU
name: "Centrus Energy Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -59.91
quant_composite_score: 20.04
market_cap: 1699988656.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 45.11
s5_dtc: 6.13
s5_pc_vol: 1.294
s5_em_5d_pct: 13.13
s5_div: 0.046
s5_wc_mat: 0.0
s5_updated: "2026-11-29"
tags:
- pillar/energy_materials
- etf/ura
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: cd077ecc691f495b7fe0cd65af7c6f08b9b2883379ec93001cfb94b163e86a75
---

# Centrus Energy Corp. (LEU)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -59.91 / 20.04 |
| Market Cap | $1.70B (Sweet Spot $2B-$80B: No) |
| Price | 85.43 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.292 / 0.880 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7011 / 1.1162 / 0.628 |
| Primary 0.45d Spread / OI / DTE | 53.97% / 168 / 46 |
| 25d Skew Norm / 5d Delta | 0.0518 / N/A |
| 25d Call Wing (Spread / OI) | 58.65% / 371.0 |
| 25d Put Wing (Spread / OI) | 53.16% / 514.0 |
| Risk Note |  | convexity_gate: spread 54.0% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: URA (2.33%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 45.11% | 6.13 | 1.2941 | 13.13% | 0.0456 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $177.90 sits 108% above current price $85.43 for LEU (20 analysts)
- **[medium] `options_skew_extreme`:** LEU 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** LEU price up 2.7% with significantly lower volume (319.42K vs 681.81K average, 0.5x), weak move that may not be sustainable
<!-- STAGE5_END -->
