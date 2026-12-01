---
ticker: EMR
name: "Emerson Electric Co."
pillar: ENERGY_MATERIALS
tier: EMERGING_EDGE
net_score: 35.72
quant_composite_score: 67.86
market_cap: 89032294000.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -17.26
s5_sv_pct: 36.05
s5_dtc: 3.32
s5_pc_vol: 0.317
s5_em_5d_pct: 4.33
s5_div: 0.199
s5_wc_mat: 0.123
s5_updated: "2026-12-01"
tags:
- pillar/energy_materials
- etf/grid
- etf/robo
- mcap/mega_corridor
- tier/emerging_edge
- gate/approved
- liquidity/normal
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 85f9ff92da25a9cdeda81b83131ef30f963691a370f43a35885948d2ba9d79dc
---

# Emerson Electric Co. (EMR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 35.72 / 67.86 |
| Market Cap | $89.03B (Sweet Spot $2B-$80B: No) |
| Price | 162.29 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.720 / 0.403 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.2942 / 0.4067 / 0.723 |
| Primary 0.45d Spread / OI / DTE | 9.71% / 1531 / 45 |
| 25d Skew Norm / 5d Delta | 0.1489 / N/A |
| 25d Call Wing (Spread / OI) | 42.11% / 656.0 |
| 25d Put Wing (Spread / OI) | 22.22% / 232.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: ROBO (1.84%), GRID (0.47%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ETN]], [[HON]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -17.26 | 36.05% | 3.32 | 0.3171 | 4.33% | 0.1988 | 0.123 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[HON]]

### PRO Anomalies
- **[medium] `options_skew_extreme`:** EMR 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** EMR price up 3.2% with lower than average volume (1.50M vs 2.52M average, 0.6x), weak move that may not be sustainable
- **[medium] `sentiment_anomaly`:** EMR showing significant sentiment anomaly: -0.33 (2.1σ below its recent baseline)
<!-- STAGE5_END -->
