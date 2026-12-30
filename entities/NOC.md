---
ticker: NOC
name: "Northrop Grumman Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 54.29
quant_composite_score: 77.15
market_cap: 82715343360.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -48.94
s5_sv_pct: 48.36
s5_dtc: 3.44
s5_pc_vol: 1.182
s5_em_5d_pct: 4.19
s5_div: -0.082
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 7a668480a56578abdbb66cd687dbf64fcee000c6d52fade69c9d56328ca79d53
---

# Northrop Grumman Corporation (NOC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 54.29 / 77.15 |
| Market Cap | $82.72B (Sweet Spot $2B-$80B: No) |
| Price | 582.24 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.741 / 0.224 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2860 / 0.2525 / 1.133 |
| Primary 0.45d Spread / OI / DTE | 34.72% / 29 / 51 |
| 25d Skew Norm / 5d Delta | 0.0930 / -0.0040 |
| 25d Call Wing (Spread / OI) | 66.67% / 19.0 |
| 25d Put Wing (Spread / OI) | 80.37% / 23.0 |
| Risk Note |  | convexity_gate: spread 34.7%; OI 29 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 27, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: SHLD (7.37%), QTUM (1.13%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[GD]], [[LHX]], [[LMT]], [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -48.94 | 48.36% | 3.44 | 1.1824 | 4.19% | -0.0821 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LHX]]

### PRO Anomalies
- **[high] `options_pc_ratio_extreme`:** NOC put/call volume ratio reached the 100th percentile of its 1-year range (6.56): put activity is unusually heavy relative to this stock's own history.
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on NOC surged to 27% of volume, well above its 20-day avg of 13%
- **[high] `volume_drop_anomaly`:** NOC shows unusual volume drop: 189.21K vs 778.12K average (0.2x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
