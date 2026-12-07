---
ticker: ADSK
name: "Autodesk, Inc."
pillar: AI_INFRA
tier: EMERGING_EDGE
net_score: 44.42
quant_composite_score: 72.21
market_cap: 50304800000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -7.4
s5_sv_pct: 70.9
s5_dtc: 4.35
s5_pc_vol: 0.364
s5_em_5d_pct: 5.36
s5_div: -0.199
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/ai_infra
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 483e10b8493b7dfadf3386b135e46abc7b537c32f663191e34f5be8fb977f8eb
---

# Autodesk, Inc. (ADSK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 44.42 / 72.21 |
| Market Cap | $50.30B (Sweet Spot $2B-$80B: Yes) |
| Price | 241.85 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.845 / 0.439 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3956 / 0.3972 / 0.996 |
| Primary 0.45d Spread / OI / DTE | 61.03% / 0 / 46 |
| 25d Skew Norm / 5d Delta | 0.0301 / 0.0813 |
| 25d Call Wing (Spread / OI) | 134.78% / 0.0 |
| 25d Put Wing (Spread / OI) | 38.60% / 0.0 |
| Risk Note |  | convexity_gate: spread 61.0%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-24 (days: -13, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: ROBO (1.26%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[PTC]], [[TRMB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -7.4 | 70.9% | 4.35 | 0.3636 | 5.36% | -0.199 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $307.69 was 27% above ADSK's recorded price of $241.85 (34 analysts)
- **[medium] `options_skew_extreme`:** ADSK 25-delta skew flattened to the 5th percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `sentiment_price_divergence`:** ADSK sentiment reads bullish (0.12) while the share price fell 4.1% on Nov 30
<!-- STAGE5_END -->
