---
ticker: NOC
name: "Northrop Grumman Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 32.44
quant_composite_score: 66.22
market_cap: 79764674080.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -31.76
s5_sv_pct: 25.18
s5_dtc: 2.42
s5_pc_vol: 0.057
s5_em_5d_pct: 3.85
s5_div: -0.141
s5_wc_mat: 0.0
s5_updated: "2026-11-29"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: d9e01fa543a5942c3229f5a0f92f21beaf0679a3ab8748416cf31c350d4d8c60
---

# Northrop Grumman Corporation (NOC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 32.44 / 66.22 |
| Market Cap | $79.76B (Sweet Spot $2B-$80B: Yes) |
| Price | 561.47 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.636 / 0.350 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2729 / 0.2653 / 1.029 |
| Primary 0.45d Spread / OI / DTE | 33.24% / 70 / 46 |
| 25d Skew Norm / 5d Delta | 0.0172 / N/A |
| 25d Call Wing (Spread / OI) | 110.79% / 214.0 |
| 25d Put Wing (Spread / OI) | 20.93% / 1566.0 |
| Risk Note |  | convexity_gate: spread 33.2%; OI 70 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (8.94%), QTUM (1.55%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[GD]], [[LHX]], [[LMT]], [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -31.76 | 25.18% | 2.42 | 0.0569 | 3.85% | -0.1415 | 0.0 |

### PRO Anomalies
- **[high] `options_pc_ratio_extreme`:** NOC put/call volume ratio fell to the 0th percentile of its 1-year range (0.06): call activity is unusually dominant relative to this stock's own history.
- **[medium] `options_skew_extreme`:** NOC 25-delta skew steepened to the 99th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `company_kpi_trend`:** NOC: Aeronautics Systems Revenue up 13.8% year over year, Q3 2025 to Q3 2026 (favorable)
<!-- STAGE5_END -->
