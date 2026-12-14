---
ticker: RTX
name: "RTX Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -8.43
quant_composite_score: 45.78
market_cap: 278038617600.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -14.45
s5_sv_pct: 55.6
s5_dtc: 4.06
s5_pc_vol: 0.568
s5_em_5d_pct: 3.58
s5_div: 0.128
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/nextgen_compute
- etf/jedi
- etf/qtum
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: b928b9c3d9c597c9d2eddde50c81d7a6052f56c85c550ebf76701b83275bf548
---

# RTX Corporation (RTX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -8.43 / 45.78 |
| Market Cap | $278.04B (Sweet Spot $2B-$80B: No) |
| Price | 206.04 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.322 / 0.394 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2529 / 0.1886 / 1.341 |
| Primary 0.45d Spread / OI / DTE | 11.76% / 4039 / 32 |
| 25d Skew Norm / 5d Delta | 0.0870 / 0.0147 |
| 25d Call Wing (Spread / OI) | 19.22% / 3336.0 |
| 25d Put Wing (Spread / OI) | 15.38% / 912.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 43, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (7.46%), QTUM (1.64%), JEDI (0.70%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[BA]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -14.45 | 55.6% | 4.06 | 0.5675 | 3.58% | 0.1283 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LMT]], [[NOC]]

### PRO Anomalies
- **[high] `company_kpi_trend`:** RTX: Defense Backlog up 59.2% year over year, Q3 2025 to Q3 2026 (favorable)
- **[medium] `options_pc_ratio_extreme`:** RTX put/call volume ratio reached the 96th percentile of its 1-year range (1.40): put activity is unusually heavy relative to this stock's own history.
- **[high] `short_volume_ratio_spike`:** Short selling pressure on RTX surged to 71% of volume, well above its 20-day avg of 15%
<!-- STAGE5_END -->
