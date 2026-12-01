---
ticker: MDB
name: "MongoDB, Inc."
pillar: NEXTGEN_COMPUTE
tier: EMERGING_EDGE
net_score: 70.02
quant_composite_score: 85.01
market_cap: 25747868471.0
execution_sweet_spot: true
options_gate: "NOTE_EARNINGS"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.82
s5_sv_pct: 46.56
s5_dtc: 2.29
s5_pc_vol: 0.741
s5_em_5d_pct: 13.26
s5_div: -0.246
s5_wc_mat: 0.158
s5_updated: "2026-11-29"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_earnings
- signal/sympathy_lag
wiki_state_hash: 8f2379f2e52c3ae546f2cdeeaa41156e0ca760025420e661a5344f4982633eb2
---

# MongoDB, Inc. (MDB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 70.02 / 85.01 |
| Market Cap | $25.75B (Sweet Spot $2B-$80B: Yes) |
| Price | 320.12 |
| Options Gate / Structure | NOTE_EARNINGS / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.825 / 0.087 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7472 / 0.7057 / 1.059 |
| Primary 0.45d Spread / OI / DTE | 22.10% / 642 / 46 |
| 25d Skew Norm / 5d Delta | 0.0771 / N/A |
| 25d Call Wing (Spread / OI) | 66.98% / 484.0 |
| 25d Put Wing (Spread / OI) | 44.14% / 610.0 |
| Risk Note |  | convexity_gate: spread 22.1% |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-01 (days: 1, tag: EARNINGS_BINARY_AVOID)
- Constituent ETFs: QTUM (1.36%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ESTC]], [[SNOW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.82 | 46.56% | 2.29 | 0.7412 | 13.26% | -0.2461 | 0.158 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ESTC]], [[SNOW]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $449.13 sits 40% above current price $320.12 for MDB (38 analysts)
- **[medium] `price_sentiment_divergence`:** MDB price up 2.1% with lower than average volume (634.54K vs 1.09M average, 0.6x), weak move that may not be sustainable
- **[medium] `earnings_upcoming`:** MongoDB, Inc. (MDB) reports earnings on 2026-12-01 (after close). Estimated EPS: $1.61 (Q3 2027)
<!-- STAGE5_END -->
