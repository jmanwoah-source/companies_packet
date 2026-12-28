---
ticker: ADSK
name: "Autodesk, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 30.47
quant_composite_score: 65.24
market_cap: 45483360000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -13.56
s5_sv_pct: 37.07
s5_dtc: 5.61
s5_pc_vol: 0.458
s5_em_5d_pct: 4.95
s5_div: -0.063
s5_wc_mat: 0.0
s5_updated: "2026-12-28"
tags:
- pillar/ai_infra
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 28b2e5d7242e2c8409d40e072fe96377a4c9c0428a35883ebe002e95e540da7f
---

# Autodesk, Inc. (ADSK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 30.47 / 65.24 |
| Market Cap | $45.48B (Sweet Spot $2B-$80B: Yes) |
| Price | 218.67 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.652 / 0.384 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3738 / 0.3569 / 1.048 |
| Primary 0.45d Spread / OI / DTE | 23.38% / 39 / 53 |
| 25d Skew Norm / 5d Delta | 0.0016 / -0.0730 |
| 25d Call Wing (Spread / OI) | 159.02% / 8.0 |
| 25d Put Wing (Spread / OI) | 27.45% / 504.0 |
| Risk Note |  | convexity_gate: spread 23.4%; OI 39 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-25 (days: 59, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (0.88%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[PTC]], [[TRMB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -13.56 | 37.07% | 5.61 | 0.4583 | 4.95% | -0.0626 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $306.95 was 40% above ADSK's recorded price of $218.67 (34 analysts)
- **[medium] `volume_drop_anomaly`:** ADSK shows unusual volume drop: 623.52K vs 1.84M average (0.3x normal), indicating decreased interest or consolidation phase
- **[medium] `sentiment_price_divergence`:** ADSK sentiment reads bullish (0.40) while the share price fell 2.0% on Dec 23
<!-- STAGE5_END -->
