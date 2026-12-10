---
ticker: ETN
name: "Eaton Corporation plc"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -62.79
quant_composite_score: 18.6
market_cap: 133170030000.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -30.7
s5_sv_pct: 41.73
s5_dtc: 2.67
s5_pc_vol: 1.072
s5_em_5d_pct: 6.39
s5_div: -0.085
s5_wc_mat: 0.0
s5_updated: "2026-12-10"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 2822f15f2e08cf8ecbd961b53fa44812ab27917b69eda513f606550c21280ac8
---

# Eaton Corporation plc (ETN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -62.79 / 18.60 |
| Market Cap | $133.17B (Sweet Spot $2B-$80B: No) |
| Price | 342.78 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.300 / 0.927 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4759 / 0.5654 / 0.842 |
| Primary 0.45d Spread / OI / DTE | 7.31% / 209 / 36 |
| 25d Skew Norm / 5d Delta | 0.0828 / 0.0238 |
| 25d Call Wing (Spread / OI) | 9.03% / 219.0 |
| 25d Put Wing (Spread / OI) | 11.65% / 503.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 54, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (7.63%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[EMR]], [[HUBB]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -30.7 | 41.73% | 2.67 | 1.0721 | 6.39% | -0.0851 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[HUBB]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** ETN sentiment reads bullish (0.10) while the share price fell 3.7% on Dec 9
- **[medium] `analyst_target_divergence`:** Analyst mean target $456.85 was 35% above ETN's recorded price of $336.56 (26 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ETN surged to 207% of volume, well above its 20-day avg of 16%
<!-- STAGE5_END -->
