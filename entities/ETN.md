---
ticker: ETN
name: "Eaton Corporation plc"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -69.81
quant_composite_score: 15.1
market_cap: 124463745000.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 9.67
s5_sv_pct: 28.44
s5_dtc: 2.67
s5_pc_vol: 0.456
s5_em_5d_pct: 6.46
s5_div: -0.041
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 56a04b0b367523d1e53d8fa80baf36618fb0e96d6ae11dbd573fe42a81491650
---

# Eaton Corporation plc (ETN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -69.81 / 15.10 |
| Market Cap | $124.46B (Sweet Spot $2B-$80B: No) |
| Price | 320.37 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.255 / 0.989 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4614 / 0.5835 / 0.791 |
| Primary 0.45d Spread / OI / DTE | 7.27% / 250 / 31 |
| 25d Skew Norm / 5d Delta | 0.1489 / 0.0661 |
| 25d Call Wing (Spread / OI) | 18.18% / 259.0 |
| 25d Put Wing (Spread / OI) | 14.29% / 358.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (7.41%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[EMR]], [[HUBB]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.67 | 28.44% | 2.67 | 0.4558 | 6.46% | -0.0411 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[GNRC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $455.27 was 43% above ETN's recorded price of $317.45 (26 analysts)
- **[medium] `options_skew_extreme`:** ETN 25-delta skew steepened to the 97th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `sentiment_price_divergence`:** ETN sentiment reads bullish (0.11) while the share price fell 4.9% on Dec 10
<!-- STAGE5_END -->
