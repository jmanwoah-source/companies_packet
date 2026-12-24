---
ticker: FORM
name: "FormFactor, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 61.65
quant_composite_score: 80.83
market_cap: 6601541020.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 18.12
s5_sv_pct: 40.84
s5_dtc: 2.08
s5_pc_vol: 0.317
s5_em_5d_pct: 9.97
s5_div: 0.262
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 4f0bb2029d34c970f38e5cb712d8dd3f04949e044b028da769cc4319bf80b4f4
---

# FormFactor, Inc. (FORM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 61.65 / 80.83 |
| Market Cap | $6.60B (Sweet Spot $2B-$80B: Yes) |
| Price | 84.20 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.702 / 0.090 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7893 / 0.8043 / 0.981 |
| Primary 0.45d Spread / OI / DTE | 22.22% / 4 / 57 |
| 25d Skew Norm / 5d Delta | 0.0793 / -0.0538 |
| 25d Call Wing (Spread / OI) | 42.62% / 33.0 |
| 25d Put Wing (Spread / OI) | 27.78% / 10.0 |
| Risk Note |  | convexity_gate: spread 22.2%; OI 4 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 41, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[AEHR]], [[COHU]], [[KLAC]], [[TER]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 18.12 | 40.84% | 2.08 | 0.3167 | 9.97% | 0.2622 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $135.20 was 78% above FORM's recorded price of $75.78 (10 analysts)
- **[medium] `price_sentiment_divergence`:** FORM price down 7.9% with significantly lower volume (0 vs 1.02M average, 0.0x), weak move that may not be sustainable
- **[medium] `options_skew_extreme`:** FORM 25-delta skew steepened to the 96th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
