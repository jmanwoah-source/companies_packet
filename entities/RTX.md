---
ticker: RTX
name: "RTX Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 5.2
quant_composite_score: 52.6
market_cap: 278038617600.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -22.04
s5_sv_pct: 38.82
s5_dtc: 4.06
s5_pc_vol: 0.632
s5_em_5d_pct: 3.51
s5_div: -0.003
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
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
wiki_state_hash: cb7e01aff92eaea47b32b885851f02cb8ac9037f4a4d6b3969cf764a15577a75
---

# RTX Corporation (RTX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 5.20 / 52.60 |
| Market Cap | $278.04B (Sweet Spot $2B-$80B: No) |
| Price | 206.04 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.420 / 0.376 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2748 / 0.1901 / 1.446 |
| Primary 0.45d Spread / OI / DTE | 12.50% / 2770 / 31 |
| 25d Skew Norm / 5d Delta | 0.0091 / -0.0596 |
| 25d Call Wing (Spread / OI) | 24.60% / 4041.0 |
| 25d Put Wing (Spread / OI) | 21.24% / 1615.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (7.46%), QTUM (1.64%), JEDI (0.70%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[BA]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -22.04 | 38.82% | 4.06 | 0.6322 | 3.51% | -0.0025 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[BA]], [[LMT]]

### PRO Anomalies
- **[high] `company_kpi_trend`:** RTX: Defense Backlog up 59.2% year over year, Q3 2025 to Q3 2026 (favorable)
- **[medium] `options_pc_ratio_extreme`:** RTX put/call volume ratio reached the 96th percentile of its 1-year range (1.40): put activity is unusually heavy relative to this stock's own history.
- **[high] `short_volume_ratio_spike`:** Short selling pressure on RTX surged to 71% of volume, well above its 20-day avg of 15%
<!-- STAGE5_END -->
