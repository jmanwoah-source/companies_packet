---
ticker: EMR
name: "Emerson Electric Co."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 15.6
quant_composite_score: 57.8
market_cap: 89032294000.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -10.77
s5_sv_pct: 58.53
s5_dtc: 3.32
s5_pc_vol: 0.186
s5_em_5d_pct: 4.54
s5_div: 0.114
s5_wc_mat: 0.123
s5_updated: "2026-11-29"
tags:
- pillar/energy_materials
- etf/grid
- etf/robo
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: 56d07832924d85c2bfe28fd5c5b81a2cf62dd97292b607f84451ebaf6e1e6ddd
---

# Emerson Electric Co. (EMR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 15.60 / 57.80 |
| Market Cap | $89.03B (Sweet Spot $2B-$80B: No) |
| Price | 162.29 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.585 / 0.451 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3095 / 0.4269 / 0.725 |
| Primary 0.45d Spread / OI / DTE | 14.17% / 2793 / 48 |
| 25d Skew Norm / 5d Delta | 0.2362 / N/A |
| 25d Call Wing (Spread / OI) | 29.63% / 1496.0 |
| 25d Put Wing (Spread / OI) | 45.26% / 653.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: ROBO (1.84%), GRID (0.47%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ETN]], [[HON]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -10.77 | 58.53% | 3.32 | 0.1863 | 4.54% | 0.1137 | 0.123 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** EMR 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** EMR price up 3.2% with lower than average volume (1.50M vs 2.52M average, 0.6x), weak move that may not be sustainable
- **[medium] `sentiment_anomaly`:** EMR showing significant sentiment anomaly: -0.33 (2.1σ below its recent baseline)
<!-- STAGE5_END -->
