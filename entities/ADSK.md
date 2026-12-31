---
ticker: ADSK
name: "Autodesk, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 16.1
quant_composite_score: 58.05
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
s5_d30: -11.77
s5_sv_pct: 54.35
s5_dtc: 5.61
s5_pc_vol: 2.009
s5_em_5d_pct: 4.95
s5_div: 0.197
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/ai_infra
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: b06c1c19318f1eafb51b9eab254c9746aa206f345888b5f8bec95a077ae6262e
---

# Autodesk, Inc. (ADSK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 16.10 / 58.05 |
| Market Cap | $45.48B (Sweet Spot $2B-$80B: Yes) |
| Price | 218.67 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.441 / 0.302 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.4097 / 0.3100 / 1.321 |
| Primary 0.45d Spread / OI / DTE | 63.69% / 43 / 50 |
| 25d Skew Norm / 5d Delta | 0.0156 / N/A |
| 25d Call Wing (Spread / OI) | 78.01% / 3.0 |
| 25d Put Wing (Spread / OI) | 93.47% / 544.0 |
| Risk Note |  | convexity_gate: spread 63.7%; OI 43 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-25 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (0.88%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[PTC]], [[TRMB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -11.77 | 54.35% | 5.61 | 2.0092 | 4.95% | 0.1972 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $306.95 was 41% above ADSK's recorded price of $216.19 (34 analysts)
- **[medium] `volume_drop_anomaly`:** ADSK shows unusual volume drop: 623.52K vs 1.84M average (0.3x normal), indicating decreased interest or consolidation phase
- **[medium] `sentiment_price_divergence`:** ADSK sentiment reads bullish (0.40) while the share price fell 2.0% on Dec 23
<!-- STAGE5_END -->
