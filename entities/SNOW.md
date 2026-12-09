---
ticker: SNOW
name: "Snowflake Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -70.65
quant_composite_score: 14.67
market_cap: 103437432000.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.0
s5_sv_pct: 64.17
s5_dtc: 3.66
s5_pc_vol: 0.656
s5_em_5d_pct: 7.42
s5_div: -0.087
s5_wc_mat: 0.024
s5_updated: "2026-12-09"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: edd22cc45daf43635233ada2e2a1b8c0bc8f7b56d9086c0675be5461e83b91e7
---

# Snowflake Inc. (SNOW)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -70.65 / 14.67 |
| Market Cap | $103.44B (Sweet Spot $2B-$80B: No) |
| Price | 293.19 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.158 / 0.906 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5327 / 0.5788 / 0.920 |
| Primary 0.45d Spread / OI / DTE | 9.72% / 5662 / 37 |
| 25d Skew Norm / 5d Delta | 0.0725 / 0.1002 |
| 25d Call Wing (Spread / OI) | 14.86% / 2422.0 |
| 25d Put Wing (Spread / OI) | 9.00% / 2877.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-02 (days: -7, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.55%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ESTC]], [[MDB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.0 | 64.17% | 3.66 | 0.6557 | 7.42% | -0.0867 | 0.024 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ESTC]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** SNOW sentiment reads bullish (0.42) while the share price fell 1.6% on Dec 8
- **[medium] `analyst_target_divergence`:** Analyst mean target $430.15 was 44% above SNOW's recorded price of $298.28 (47 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on SNOW surged to 313% of volume, well above its 20-day avg of 25%
<!-- STAGE5_END -->
