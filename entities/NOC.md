---
ticker: NOC
name: "Northrop Grumman Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 40.9
quant_composite_score: 70.45
market_cap: 82715343360.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -31.05
s5_sv_pct: 48.49
s5_dtc: 3.44
s5_pc_vol: 6.557
s5_em_5d_pct: 4.33
s5_div: -0.147
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 942df7a7203ea1bd1acabbce691245db4b5be00147da1af46dd3ecd99b630957
---

# Northrop Grumman Corporation (NOC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 40.90 / 70.45 |
| Market Cap | $82.72B (Sweet Spot $2B-$80B: No) |
| Price | 582.24 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.548 / 0.179 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.3015 / 0.2525 / 1.194 |
| Primary 0.45d Spread / OI / DTE | 15.56% / 103 / 52 |
| 25d Skew Norm / 5d Delta | 0.0730 / -0.0240 |
| 25d Call Wing (Spread / OI) | 93.92% / 88.0 |
| 25d Put Wing (Spread / OI) | 55.07% / 60.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 28, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: SHLD (7.37%), QTUM (1.13%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[GD]], [[LHX]], [[LMT]], [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -31.05 | 48.49% | 3.44 | 6.5574 | 4.33% | -0.1474 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LHX]]

### PRO Anomalies
- **[high] `options_pc_ratio_extreme`:** NOC put/call volume ratio reached the 100th percentile of its 1-year range (6.56): put activity is unusually heavy relative to this stock's own history.
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on NOC surged to 27% of volume, well above its 20-day avg of 13%
- **[high] `volume_drop_anomaly`:** NOC shows unusual volume drop: 189.21K vs 778.12K average (0.2x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
