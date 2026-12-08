---
ticker: ETN
name: "Eaton Corporation plc"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -54.05
quant_composite_score: 22.97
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
s5_d30: -13.8
s5_sv_pct: 42.16
s5_dtc: 2.31
s5_pc_vol: 0.814
s5_em_5d_pct: 6.46
s5_div: 0.043
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: c51a3c9056087aa9d9abf93468606bb1d62ffac9a785e62e9d76387e68de748f
---

# Eaton Corporation plc (ETN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -54.05 / 22.97 |
| Market Cap | $133.17B (Sweet Spot $2B-$80B: No) |
| Price | 342.78 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.349 / 0.863 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4515 / 0.5881 / 0.768 |
| Primary 0.45d Spread / OI / DTE | 4.08% / 231 / 38 |
| 25d Skew Norm / 5d Delta | 0.0961 / 0.0453 |
| 25d Call Wing (Spread / OI) | 10.26% / 480.0 |
| 25d Put Wing (Spread / OI) | 10.13% / 566.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (7.63%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[EMR]], [[HUBB]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -13.8 | 42.16% | 2.31 | 0.8143 | 6.46% | 0.0429 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[HUBB]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** ETN sentiment reads bullish (0.25) while the share price fell 1.9% on Dec 7
- **[medium] `analyst_target_divergence`:** Analyst mean target $457.44 was 39% above ETN's recorded price of $328.21 (27 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ETN surged to 121% of volume, well above its 20-day avg of 17%
<!-- STAGE5_END -->
