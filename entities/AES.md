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
s5_d30: -24.51
s5_sv_pct: 21.86
s5_dtc: 3.45
s5_pc_vol: 0.488
s5_em_5d_pct: 18.07
s5_div: 0.015
s5_wc_mat: 0.0
s5_updated: "2026-12-02"
tags:
- pillar/energy_materials
- etf/grid
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/note_convexity
wiki_state_hash: 65de6fb88c09fcc6ac6919a0172aeda3b0ae7c5b2d70c4dac3cccd28b74456f6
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
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (0.05%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -24.51 | 21.86% | 3.45 | 0.488 | 18.07% | 0.0148 | 0.0 |

### PRO Anomalies
- **[high] `options_iv_rank_spike`:** AES implied volatility is at an IV rank of 100 out of 100 for the past year (ATM IV 128%): the options market is pricing unusually large moves versus this stock's own history.
- **[medium] `options_oi_wall_concentration`:** AES has a large put open-interest wall at the $10 strike for 2027-01-15: 17,740 contracts, 19% of all put open interest. Large walls often act as reference levels into expiry.
- **[medium] `options_oi_wall_concentration`:** AES has a large call open-interest wall at the $15 strike for 2027-01-15: 13,792 contracts, 19% of all call open interest. Large walls often act as reference levels into expiry.
<!-- STAGE5_END -->
