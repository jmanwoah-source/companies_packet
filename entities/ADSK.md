---
ticker: ADSK
name: "Autodesk, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -13.42
quant_composite_score: 43.29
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
s5_d30: -28.5
s5_sv_pct: 60.89
s5_dtc: 4.24
s5_pc_vol: 1.076
s5_em_5d_pct: 5.23
s5_div: -0.131
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/ai_infra
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 024bcf2fb88e99b7c45c6f0bfe2222dc64bf370a99937093a1971aad2c63e1ed
---

# Autodesk, Inc. (ADSK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -13.42 / 43.29 |
| Market Cap | $47.72B (Sweet Spot $2B-$80B: Yes) |
| Price | 229.44 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.437 / 0.551 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3775 / 0.3931 / 0.960 |
| Primary 0.45d Spread / OI / DTE | 71.26% / 1 / 42 |
| 25d Skew Norm / 5d Delta | 0.0665 / 0.0531 |
| 25d Call Wing (Spread / OI) | 144.83% / 0.0 |
| 25d Put Wing (Spread / OI) | 129.41% / 0.0 |
| Risk Note |  | convexity_gate: spread 71.3%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: ROBO (1.30%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[PTC]], [[TRMB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -28.5 | 60.89% | 4.24 | 1.0757 | 5.23% | -0.1307 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $306.95 was 40% above ADSK's recorded price of $218.53 (34 analysts)
- **[medium] `options_skew_extreme`:** ADSK 25-delta skew steepened to the 96th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** ADSK price down 4.0% with significantly lower volume (0 vs 1.84M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
