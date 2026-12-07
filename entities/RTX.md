---
ticker: RTX
name: "RTX Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 32.36
quant_composite_score: 66.18
market_cap: 278335494400.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 40.37
s5_dtc: 3.21
s5_pc_vol: 0.435
s5_em_5d_pct: 3.58
s5_div: 0.487
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/nextgen_compute
- etf/jedi
- etf/qtum
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- signal/skew_extreme
wiki_state_hash: d875fbef6c833c5f21ee632010f698d351e2ad88533ffcaa9d5b38267bfe18b1
---

# RTX Corporation (RTX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 32.36 / 66.18 |
| Market Cap | $278.34B (Sweet Spot $2B-$80B: No) |
| Price | 206.26 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.671 / 0.385 |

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

- Earnings: 2027-01-26 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (7.58%), QTUM (1.52%), JEDI (0.67%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[BA]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 40.37% | 3.21 | 0.4353 | 3.58% | 0.4867 | 0.0 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** RTX 25-delta skew flattened to the 3rd percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `volume_drop_anomaly`:** RTX shows unusual volume drop: 1.68M vs 4.27M average (0.4x normal), indicating decreased interest or consolidation phase
- **[high] `company_kpi_trend`:** RTX: Free Cash Flow down 47.4% year over year, Q3 2025 to Q3 2026 (unfavorable)
<!-- STAGE5_END -->
