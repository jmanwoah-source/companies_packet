---
ticker: EQIX
name: "Equinix, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -54.02
quant_composite_score: 22.99
market_cap: 97490607021.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -16.43
s5_sv_pct: 41.12
s5_dtc: 2.13
s5_pc_vol: 2.339
s5_em_5d_pct: 4.26
s5_div: 0.079
s5_wc_mat: 0.136
s5_updated: "2026-12-03"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- signal/skew_extreme
wiki_state_hash: edbf46e34c8ece2fee5b367cb9c93042e38f0618ec8574ae1291afa09c296bc1
---

# Equinix, Inc. (EQIX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -54.02 / 22.99 |
| Market Cap | $97.49B (Sweet Spot $2B-$80B: No) |
| Price | 984.87 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.247 / 0.761 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (14.18%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DLR]], [[GDS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -16.43 | 41.12% | 2.13 | 2.3389 | 4.26% | 0.0794 | 0.136 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $1234.88 sits 25% above current price $983.30 for EQIX (32 analysts)
- **[high] `volume_spike_anomaly`:** EQIX shows unusual volume spike: 2.48M vs 762.38K average (3.3x normal), indicating increased interest or potential news catalyst
- **[medium] `sentiment_3std_deviation`:** EQIX Sentiment is significantly below, 3.2 standard deviations below baseline (current: -0.33, baseline: 0.44)
<!-- STAGE5_END -->
