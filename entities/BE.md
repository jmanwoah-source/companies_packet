---
ticker: BE
name: "Bloom Energy Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 71.73
quant_composite_score: 85.86
market_cap: 63716973046.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 15.52
s5_sv_pct: 52.4
s5_dtc: 1.08
s5_pc_vol: 0.737
s5_em_5d_pct: 12.51
s5_div: -0.003
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/energy_materials
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: d1e2f38455c82a05b353f074cdc57c116aae7b4c37473080fb1dc353faac9498
---

# Bloom Energy Corporation (BE)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 71.73 / 85.86 |
| Market Cap | $63.72B (Sweet Spot $2B-$80B: Yes) |
| Price | 215.51 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 1.064 / 0.297 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9411 / 1.5116 / 0.623 |
| Primary 0.45d Spread / OI / DTE | 5.73% / 2239 / 39 |
| 25d Skew Norm / 5d Delta | 0.0709 / 0.0813 |
| 25d Call Wing (Spread / OI) | 6.71% / 5357.0 |
| 25d Put Wing (Spread / OI) | 8.19% / 2058.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 59, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ENPH]], [[FCEL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 15.52 | 52.4% | 1.08 | 0.7372 | 12.51% | -0.0028 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[FCEL]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** BE sentiment reads bullish (0.26) while the share price fell 9.0% on Dec 6
- **[medium] `analyst_target_divergence`:** Analyst mean target $278.73 was 29% above BE's recorded price of $215.51 (26 analysts)
- **[high] `mentions_3std_deviation`:** BE Mentions is significantly above, 8.6 standard deviations above baseline (current: 175.00, baseline: 27.69)
<!-- STAGE5_END -->
