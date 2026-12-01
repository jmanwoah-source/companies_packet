---
ticker: MKSI
name: "MKS Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 14.81
quant_composite_score: 57.4
market_cap: 12817461036.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -24.46
s5_sv_pct: 42.25
s5_dtc: 2.74
s5_pc_vol: 0.128
s5_em_5d_pct: 10.31
s5_div: -0.027
s5_wc_mat: null
s5_updated: "2026-12-01"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 116dc7ecd5129acf9ecad76fe0fb5de52b471652f912dc6281bbca6c87ebb058
---

# MKS Inc. (MKSI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 14.81 / 57.40 |
| Market Cap | $12.82B (Sweet Spot $2B-$80B: Yes) |
| Price | 189.55 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.630 / 0.503 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6186 / 0.9728 / 0.636 |
| Primary 0.45d Spread / OI / DTE | 19.93% / 133 / 45 |
| 25d Skew Norm / 5d Delta | 0.0972 / N/A |
| 25d Call Wing (Spread / OI) | 35.90% / 122.0 |
| 25d Put Wing (Spread / OI) | 37.50% / 38.0 |
| Risk Note |  | convexity_gate: spread 19.9% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.88%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[AEIS]], [[ENTG]], [[Q]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -24.46 | 42.25% | 2.74 | 0.1283 | 10.31% | -0.0268 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $332.71 sits 67% above current price $198.45 for MKSI (14 analysts)
- **[medium] `price_sentiment_divergence`:** MKSI price up 3.1% with significantly lower volume (653.29K vs 1.62M average, 0.4x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** MKSI shows unusual volume drop: 653.29K vs 1.62M average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
