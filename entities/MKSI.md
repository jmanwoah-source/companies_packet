---
ticker: MKSI
name: "MKS Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 61.2
quant_composite_score: 80.6
market_cap: 14421418703.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 34.95
s5_dtc: 3.05
s5_pc_vol: 1.562
s5_em_5d_pct: 8.59
s5_div: -0.089
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 83499a918930e6360b4ec099a881c9ab587e560499c3c8536bb682ae4d954124
---

# MKS Inc. (MKSI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 61.20 / 80.60 |
| Market Cap | $14.42B (Sweet Spot $2B-$80B: Yes) |
| Price | 213.27 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.907 / 0.302 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6209 / 0.8779 / 0.707 |
| Primary 0.45d Spread / OI / DTE | 21.12% / 10 / 60 |
| 25d Skew Norm / 5d Delta | 0.0427 / -0.0283 |
| 25d Call Wing (Spread / OI) | 46.75% / 121.0 |
| 25d Put Wing (Spread / OI) | 38.20% / 4.0 |
| Risk Note |  | convexity_gate: spread 21.1%; OI 10 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (0.92%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[AEIS]], [[ENTG]], [[Q]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 34.95% | 3.05 | 1.5619 | 8.59% | -0.0886 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $330.21 was 51% above MKSI's recorded price of $217.62 (14 analysts)
- **[medium] `price_sentiment_divergence`:** MKSI price up 6.0% with significantly lower volume (0 vs 1.16M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** MKSI price up 6.8% with significantly lower volume (0 vs 1.14M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
