---
ticker: SNOW
name: "Snowflake Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -76.22
quant_composite_score: 11.89
market_cap: 94393000000.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -7.78
s5_sv_pct: 45.56
s5_dtc: 3.64
s5_pc_vol: 0.616
s5_em_5d_pct: 8.11
s5_div: -0.086
s5_wc_mat: 0.024
s5_updated: "2026-12-16"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 827f99631f519f4298f89e7cd525adb07dbaafafd71453d9c84d53d6e526b47c
---

# Snowflake Inc. (SNOW)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -76.22 / 11.89 |
| Market Cap | $94.39B (Sweet Spot $2B-$80B: No) |
| Price | 265.00 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.190 / 1.041 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5664 / 0.6336 / 0.894 |
| Primary 0.45d Spread / OI / DTE | 1.37% / 1282 / 30 |
| 25d Skew Norm / 5d Delta | 0.1216 / 0.0675 |
| 25d Call Wing (Spread / OI) | 4.65% / 2496.0 |
| 25d Put Wing (Spread / OI) | 2.21% / 5857.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-02 (days: -14, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.65%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ESTC]], [[MDB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -7.78 | 45.56% | 3.64 | 0.6163 | 8.11% | -0.0864 | 0.024 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ESTC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $431.24 was 52% above SNOW's recorded price of $281.93 (46 analysts)
- **[medium] `options_skew_extreme`:** SNOW 25-delta skew flattened to the 0th percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `price_sentiment_divergence`:** SNOW price up 4.9% with significantly lower volume (0 vs 8.42M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
