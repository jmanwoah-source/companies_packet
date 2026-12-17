---
ticker: ADSK
name: "Autodesk, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -9.23
quant_composite_score: 45.39
market_cap: 47723520000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -7.05
s5_sv_pct: 67.06
s5_dtc: 4.24
s5_pc_vol: 1.174
s5_em_5d_pct: 5.57
s5_div: -0.133
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/ai_infra
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 5bdb22d5c294b2355f1f921cf2a5b880758afa50e7aff482a5fe2d125304a0c0
---

# Autodesk, Inc. (ADSK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -9.23 / 45.39 |
| Market Cap | $47.72B (Sweet Spot $2B-$80B: Yes) |
| Price | 229.44 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.432 / 0.510 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3850 / 0.3890 / 0.990 |
| Primary 0.45d Spread / OI / DTE | 66.67% / 0 / 43 |
| 25d Skew Norm / 5d Delta | 0.0421 / N/A |
| 25d Call Wing (Spread / OI) | 147.43% / 1.0 |
| 25d Put Wing (Spread / OI) | 175.61% / 1.0 |
| Risk Note |  | convexity_gate: spread 66.7%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: ROBO (1.30%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[PTC]], [[TRMB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -7.05 | 67.06% | 4.24 | 1.1743 | 5.57% | -0.1331 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $306.95 was 41% above ADSK's recorded price of $216.81 (34 analysts)
- **[medium] `options_skew_extreme`:** ADSK 25-delta skew steepened to the 96th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** ADSK price down 4.0% with significantly lower volume (0 vs 1.84M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
