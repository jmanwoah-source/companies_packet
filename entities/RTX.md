---
ticker: RTX
name: "RTX Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 24.88
quant_composite_score: 62.44
market_cap: 278335494400.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 3.54
s5_sv_pct: 45.87
s5_dtc: 3.21
s5_pc_vol: 0.43
s5_em_5d_pct: 3.51
s5_div: 0.008
s5_wc_mat: 0.0
s5_updated: "2026-12-04"
tags:
- pillar/nextgen_compute
- etf/jedi
- etf/qtum
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 64987af439ffb969045aa1d0b1ef095650ccdca1f3c32b5fb1863a557455f062
---

# RTX Corporation (RTX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 24.88 / 62.44 |
| Market Cap | $278.34B (Sweet Spot $2B-$80B: No) |
| Price | 206.26 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.678 / 0.463 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2695 / 0.2677 / 1.007 |
| Primary 0.45d Spread / OI / DTE | 35.21% / 0 / 49 |
| 25d Skew Norm / 5d Delta | 0.0119 / -0.0895 |
| 25d Call Wing (Spread / OI) | 32.21% / 3.0 |
| 25d Put Wing (Spread / OI) | 50.46% / 0.0 |
| Risk Note |  | convexity_gate: spread 35.2%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 52, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (7.58%), QTUM (1.52%), JEDI (0.67%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[BA]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 3.54 | 45.87% | 3.21 | 0.4297 | 3.51% | 0.0083 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LMT]]

### PRO Anomalies
- **[medium] `options_skew_extreme`:** RTX 25-delta skew flattened to the 3rd percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `volume_drop_anomaly`:** RTX shows unusual volume drop: 1.68M vs 4.27M average (0.4x normal), indicating decreased interest or consolidation phase
- **[high] `company_kpi_trend`:** RTX: Free Cash Flow down 47.4% year over year, Q3 2025 to Q3 2026 (unfavorable)
<!-- STAGE5_END -->
