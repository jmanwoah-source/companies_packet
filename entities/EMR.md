---
ticker: EMR
name: "Emerson Electric Co."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -32.09
quant_composite_score: 33.96
market_cap: 91605228000.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 10.2
s5_sv_pct: 36.19
s5_dtc: 3.77
s5_pc_vol: 0.545
s5_em_5d_pct: 4.81
s5_div: -0.084
s5_wc_mat: 0.123
s5_updated: "2026-12-10"
tags:
- pillar/energy_materials
- etf/grid
- etf/robo
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 05a731addc92941e5ea0f021a2238f647baf311985e483114d6e95067bfe6ce2
---

# Emerson Electric Co. (EMR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -32.09 / 33.96 |
| Market Cap | $91.61B (Sweet Spot $2B-$80B: No) |
| Price | 166.98 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.359 / 0.642 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3644 / 0.3774 / 0.966 |
| Primary 0.45d Spread / OI / DTE | 17.89% / 461 / 36 |
| 25d Skew Norm / 5d Delta | 0.0807 / 0.1537 |
| 25d Call Wing (Spread / OI) | 34.34% / 2789.0 |
| 25d Put Wing (Spread / OI) | 59.15% / 453.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 54, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.81%), GRID (0.46%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ETN]], [[HON]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 10.2 | 36.19% | 3.77 | 0.5453 | 4.81% | -0.0843 | 0.123 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[HON]]

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on EMR surged to 151% of volume, well above its 20-day avg of 16%
- **[medium] `sentiment_price_divergence`:** EMR sentiment reads bullish (0.25) while the share price fell 2.7% on Dec 9
- **[medium] `options_skew_extreme`:** EMR 25-delta skew flattened to the 4th percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
<!-- STAGE5_END -->
