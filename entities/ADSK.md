---
ticker: ADSK
name: "Autodesk, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 15.63
quant_composite_score: 57.82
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
s5_d30: 5.8
s5_sv_pct: 43.93
s5_dtc: 5.61
s5_pc_vol: 2.257
s5_em_5d_pct: 5.09
s5_div: -0.101
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/ai_infra
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: d8b0b710c078aeecc5301daabd4169c533449407d46042a1a32e1cd9e1bec3fe
---

# Autodesk, Inc. (ADSK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 15.63 / 57.82 |
| Market Cap | $45.48B (Sweet Spot $2B-$80B: Yes) |
| Price | 218.67 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.571 / 0.437 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3540 / 0.3429 / 1.032 |
| Primary 0.45d Spread / OI / DTE | 31.71% / 49 / 52 |
| 25d Skew Norm / 5d Delta | 0.0757 / 0.0905 |
| 25d Call Wing (Spread / OI) | 70.34% / 2.0 |
| 25d Put Wing (Spread / OI) | 87.83% / 540.0 |
| Risk Note |  | convexity_gate: spread 31.7%; OI 49 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-25 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (0.88%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[PTC]], [[TRMB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.8 | 43.93% | 5.61 | 2.257 | 5.09% | -0.1006 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $306.95 was 41% above ADSK's recorded price of $216.89 (34 analysts)
- **[medium] `volume_drop_anomaly`:** ADSK shows unusual volume drop: 623.52K vs 1.84M average (0.3x normal), indicating decreased interest or consolidation phase
- **[medium] `sentiment_price_divergence`:** ADSK sentiment reads bullish (0.40) while the share price fell 2.0% on Dec 23
<!-- STAGE5_END -->
