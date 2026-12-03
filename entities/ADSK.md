---
ticker: ADSK
name: "Autodesk, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 25.35
quant_composite_score: 62.67
market_cap: 52391040756.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -10.78
s5_sv_pct: 63.42
s5_dtc: 4.35
s5_pc_vol: 0.38
s5_em_5d_pct: 5.23
s5_div: -0.019
s5_wc_mat: 0.0
s5_updated: "2026-12-03"
tags:
- pillar/ai_infra
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: f4314842ef685856585e42c01d007631b46f4c24912511b42d62a54c4a086681
---

# Autodesk, Inc. (ADSK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 25.35 / 62.67 |
| Market Cap | $52.39B (Sweet Spot $2B-$80B: Yes) |
| Price | 251.88 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.794 / 0.574 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3650 / 0.4472 / 0.816 |
| Primary 0.45d Spread / OI / DTE | 83.42% / 0 / 50 |
| 25d Skew Norm / 5d Delta | -0.0512 / -0.1215 |
| 25d Call Wing (Spread / OI) | 180.95% / 0.0 |
| 25d Put Wing (Spread / OI) | 157.69% / 0.0 |
| Risk Note |  | convexity_gate: spread 83.4%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-24 (days: -9, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: ROBO (1.44%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[PTC]], [[TRMB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -10.78 | 63.42% | 4.35 | 0.3804 | 5.23% | -0.0192 | 0.0 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** ADSK 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `sentiment_price_divergence`:** ADSK sentiment reads bullish (0.12) while the share price fell 4.1% on Nov 30
- **[medium] `analyst_target_divergence`:** Analyst mean target $307.69 sits 27% above current price $241.56 for ADSK (34 analysts)
<!-- STAGE5_END -->
