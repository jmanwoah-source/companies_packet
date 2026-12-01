---
ticker: AES
name: "The AES Corporation"
pillar: ENERGY_MATERIALS
tier: WATCHLIST
net_score: -71.67
quant_composite_score: 14.17
market_cap: 10724876810.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 27.98
s5_dtc: 3.45
s5_pc_vol: 1.165
s5_em_5d_pct: 11.89
s5_div: -0.018
s5_wc_mat: 0.0
s5_updated: "2026-12-01"
tags:
- pillar/energy_materials
- etf/grid
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/note_convexity
wiki_state_hash: 224a90ef163e39a41fe19adc47e8407090697265ffb3b986ee7b86f0f09c1c52
---

# The AES Corporation (AES)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -71.67 / 14.17 |
| Market Cap | $10.72B (Sweet Spot $2B-$80B: Yes) |
| Price | 15.03 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.131 / 0.897 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (0.05%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 27.98% | 3.45 | 1.1646 | 11.89% | -0.0178 | 0.0 |

### PRO Anomalies
- **[medium] `options_oi_wall_concentration`:** AES has a large put open-interest wall at the $15 strike for 2026-12-18: 18,343 contracts, 19% of all put open interest. Large walls often act as reference levels into expiry.
- **[medium] `volume_drop_anomaly`:** AES shows unusual volume drop: 6.76M vs 17.06M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `options_pc_ratio_extreme`:** AES put/call volume ratio reached the 98th percentile of its 1-year range (7.50): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
