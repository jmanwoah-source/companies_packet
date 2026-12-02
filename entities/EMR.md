---
ticker: EMR
name: "Emerson Electric Co."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 28.6
quant_composite_score: 64.3
market_cap: 89032294000.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.25
s5_sv_pct: 53.28
s5_dtc: 3.32
s5_pc_vol: 0.365
s5_em_5d_pct: 3.99
s5_div: 0.162
s5_wc_mat: 0.123
s5_updated: "2026-12-02"
tags:
- pillar/energy_materials
- etf/grid
- etf/robo
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- signal/skew_extreme
wiki_state_hash: f958a6c5917231aaa75f179b4ae127a46593a92ef811d454e811e0c1af093cfe
---

# Emerson Electric Co. (EMR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 28.60 / 64.30 |
| Market Cap | $89.03B (Sweet Spot $2B-$80B: No) |
| Price | 162.29 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.600 / 0.350 |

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
- Constituent ETFs: ROBO (1.84%), GRID (0.47%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ETN]], [[HON]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.25 | 53.28% | 3.32 | 0.3651 | 3.99% | 0.1618 | 0.123 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** EMR 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** EMR price up 3.2% with lower than average volume (1.50M vs 2.52M average, 0.6x), weak move that may not be sustainable
- **[medium] `sentiment_anomaly`:** EMR showing significant sentiment anomaly: -0.33 (2.1σ below its recent baseline)
<!-- STAGE5_END -->
