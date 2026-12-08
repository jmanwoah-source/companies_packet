---
ticker: RTX
name: "RTX Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 1.78
quant_composite_score: 50.89
market_cap: 278335494400.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -18.64
s5_sv_pct: 48.61
s5_dtc: 3.21
s5_pc_vol: 0.686
s5_em_5d_pct: 3.65
s5_div: 0.498
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/nextgen_compute
- etf/jedi
- etf/qtum
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: a778e80327f542e1638450e3cbee3cc39d34d197444c3669ab3633566e443791
---

# RTX Corporation (RTX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 1.78 / 50.89 |
| Market Cap | $278.34B (Sweet Spot $2B-$80B: No) |
| Price | 206.26 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.511 / 0.496 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2592 / 0.2365 / 1.096 |
| Primary 0.45d Spread / OI / DTE | 18.39% / 3998 / 38 |
| 25d Skew Norm / 5d Delta | 0.0517 / 0.0977 |
| 25d Call Wing (Spread / OI) | 26.25% / 3381.0 |
| 25d Put Wing (Spread / OI) | 11.04% / 885.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (7.58%), QTUM (1.52%), JEDI (0.67%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[BA]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -18.64 | 48.61% | 3.21 | 0.6864 | 3.65% | 0.4982 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[BA]]

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on RTX surged to 198% of volume, well above its 20-day avg of 15%
- **[medium] `options_skew_extreme`:** RTX 25-delta skew flattened to the 3rd percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `volume_drop_anomaly`:** RTX shows unusual volume drop: 1.68M vs 4.27M average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
