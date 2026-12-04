---
ticker: AMT
name: "American Tower Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -5.07
quant_composite_score: 47.47
market_cap: 85763876520.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -7.46
s5_sv_pct: 35.6
s5_dtc: 2.49
s5_pc_vol: 0.287
s5_em_5d_pct: 3.37
s5_div: 0.386
s5_wc_mat: 0.0
s5_updated: "2026-12-04"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
wiki_state_hash: 0f2623870ee9e4d879471ec8c66928fe6a1bb3ea21bd87f03d350889d4bfdcb0
---

# American Tower Corporation (AMT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -5.07 / 47.47 |
| Market Cap | $85.76B (Sweet Spot $2B-$80B: No) |
| Price | 184.93 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.489 / 0.532 |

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
- Constituent ETFs: DTCR (16.23%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CCI]], [[SBAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -7.46 | 35.6% | 2.49 | 0.2874 | 3.37% | 0.3863 | 0.0 |

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** AMT put/call volume ratio fell to the 3rd percentile of its 1-year range (0.10): call activity is unusually dominant relative to this stock's own history.
- **[medium] `volume_spike_anomaly`:** AMT shows unusual volume spike: 6.47M vs 2.48M average (2.6x normal), indicating increased interest or potential news catalyst
- **[medium] `volume_drop_anomaly`:** AMT shows unusual volume drop: 958.78K vs 2.21M average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
