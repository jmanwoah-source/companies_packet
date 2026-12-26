---
ticker: ADSK
name: "Autodesk, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 22.87
quant_composite_score: 61.44
market_cap: 45483360000.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -18.64
s5_sv_pct: 37.07
s5_dtc: 5.61
s5_pc_vol: 0.458
s5_em_5d_pct: 4.95
s5_div: -0.073
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/ai_infra
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: 3fda216b969f636ab134f37374332929be350f24460f355e2980f4d02c07edc7
---

# Autodesk, Inc. (ADSK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 22.87 / 61.44 |
| Market Cap | $45.48B (Sweet Spot $2B-$80B: Yes) |
| Price | 218.67 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.596 / 0.398 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3718 / 0.3638 / 1.022 |
| Primary 0.45d Spread / OI / DTE | 11.36% / 49 / 57 |
| 25d Skew Norm / 5d Delta | -0.0148 / -0.0813 |
| 25d Call Wing (Spread / OI) | 61.90% / 2.0 |
| 25d Put Wing (Spread / OI) | 15.69% / 504.0 |
| Risk Note |  | convexity_gate: OI 49 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: ROBO (0.88%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[PTC]], [[TRMB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -18.64 | 37.07% | 5.61 | 0.4583 | 4.95% | -0.0733 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $306.95 was 40% above ADSK's recorded price of $218.67 (34 analysts)
- **[medium] `volume_drop_anomaly`:** ADSK shows unusual volume drop: 623.52K vs 1.84M average (0.3x normal), indicating decreased interest or consolidation phase
- **[medium] `sentiment_price_divergence`:** ADSK sentiment reads bullish (0.40) while the share price fell 2.0% on Dec 23
<!-- STAGE5_END -->
