---
ticker: FORM
name: "FormFactor, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 75.22
quant_composite_score: 87.61
market_cap: 6601541020.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 25.36
s5_sv_pct: 39.63
s5_dtc: 2.08
s5_pc_vol: 0.769
s5_em_5d_pct: 10.24
s5_div: 0.254
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 8154cc950ee562ddbcf8c91c853148cbd39fac8bf3efc0ca428888ed2249e023
---

# FormFactor, Inc. (FORM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 75.22 / 87.61 |
| Market Cap | $6.60B (Sweet Spot $2B-$80B: Yes) |
| Price | 84.20 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.932 / 0.100 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7842 / 0.8907 / 0.880 |
| Primary 0.45d Spread / OI / DTE | 32.26% / 7 / 58 |
| 25d Skew Norm / 5d Delta | 0.0663 / -0.0668 |
| 25d Call Wing (Spread / OI) | 45.61% / 5.0 |
| 25d Put Wing (Spread / OI) | 63.83% / 21.0 |
| Risk Note |  | convexity_gate: spread 32.3%; OI 7 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[AEHR]], [[COHU]], [[KLAC]], [[TER]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 25.36 | 39.63% | 2.08 | 0.7687 | 10.24% | 0.2535 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $135.20 was 80% above FORM's recorded price of $75.07 (10 analysts)
- **[medium] `price_sentiment_divergence`:** FORM price down 7.9% with significantly lower volume (0 vs 1.02M average, 0.0x), weak move that may not be sustainable
- **[medium] `options_skew_extreme`:** FORM 25-delta skew steepened to the 96th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
