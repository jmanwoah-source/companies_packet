---
ticker: PWR
name: "Quanta Services, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -33.55
quant_composite_score: 33.23
market_cap: 99146972770.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 25.58
s5_sv_pct: 54.47
s5_dtc: 2.53
s5_pc_vol: 0.25
s5_em_5d_pct: 6.67
s5_div: -0.112
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 82ade1883c9e4229213972c93b6ab6501ea12270497edc9088825f9e7f572c90
---

# Quanta Services, Inc. (PWR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -33.55 / 33.23 |
| Market Cap | $99.15B (Sweet Spot $2B-$80B: No) |
| Price | 658.01 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.417 / 0.714 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4391 / 0.7384 / 0.595 |
| Primary 0.45d Spread / OI / DTE | 18.42% / 115 / 28 |
| 25d Skew Norm / 5d Delta | 0.0872 / N/A |
| 25d Call Wing (Spread / OI) | 28.04% / 387.0 |
| 25d Put Wing (Spread / OI) | 20.53% / 82.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (9.65%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ETN]], [[MYRG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 25.58 | 54.47% | 2.53 | 0.2502 | 6.67% | -0.1117 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MTZ]]

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** PWR put/call volume ratio fell to the 2nd percentile of its 1-year range (0.25): call activity is unusually dominant relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** PWR price up 7.7% with significantly lower volume (0 vs 1.49M average, 0.0x), weak move that may not be sustainable
- **[medium] `analyst_target_divergence`:** Analyst mean target $763.02 was 25% above PWR's recorded price of $606.01 (31 analysts)
<!-- STAGE5_END -->
