---
ticker: ADSK
name: "Autodesk, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 2.31
quant_composite_score: 51.15
market_cap: 45483360000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -30.69
s5_sv_pct: 61.37
s5_dtc: 5.61
s5_pc_vol: 1.339
s5_em_5d_pct: 5.29
s5_div: 0.221
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/ai_infra
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 6661880703a58167a0b7932347c41532eaf8e54e7e5292e3cb60e045e4053477
---

# Autodesk, Inc. (ADSK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 2.31 / 51.15 |
| Market Cap | $45.48B (Sweet Spot $2B-$80B: Yes) |
| Price | 218.67 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.377 / 0.358 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.3863 / 0.3263 / 1.184 |
| Primary 0.45d Spread / OI / DTE | 47.79% / 39 / 51 |
| 25d Skew Norm / 5d Delta | 0.1035 / 0.1183 |
| 25d Call Wing (Spread / OI) | 131.58% / 9.0 |
| 25d Put Wing (Spread / OI) | 30.77% / 541.0 |
| Risk Note |  | convexity_gate: spread 47.8%; OI 39 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-25 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (0.88%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[PTC]], [[TRMB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -30.69 | 61.37% | 5.61 | 1.3394 | 5.29% | 0.2207 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $306.95 was 39% above ADSK's recorded price of $220.18 (34 analysts)
- **[medium] `volume_drop_anomaly`:** ADSK shows unusual volume drop: 623.52K vs 1.84M average (0.3x normal), indicating decreased interest or consolidation phase
- **[medium] `sentiment_price_divergence`:** ADSK sentiment reads bullish (0.40) while the share price fell 2.0% on Dec 23
<!-- STAGE5_END -->
