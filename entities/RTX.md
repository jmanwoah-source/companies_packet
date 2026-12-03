---
ticker: RTX
name: "RTX Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -18.27
quant_composite_score: 40.86
market_cap: 267836851200.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 1.41
s5_sv_pct: 49.88
s5_dtc: 3.21
s5_pc_vol: 1.119
s5_em_5d_pct: 3.37
s5_div: 0.304
s5_wc_mat: 0.0
s5_updated: "2026-12-03"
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
wiki_state_hash: 418a5b3f8041902ce26f3308cac66d921c825f70fce4f1bc9f48066a3e200f3d
---

# RTX Corporation (RTX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -18.27 / 40.86 |
| Market Cap | $267.84B (Sweet Spot $2B-$80B: No) |
| Price | 198.48 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.547 / 0.704 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.2477 / 0.2850 / 0.869 |
| Primary 0.45d Spread / OI / DTE | 66.09% / 0 / 50 |
| 25d Skew Norm / 5d Delta | -0.0460 / -0.1474 |
| 25d Call Wing (Spread / OI) | 74.32% / 0.0 |
| 25d Put Wing (Spread / OI) | 125.88% / 0.0 |
| Risk Note |  | convexity_gate: spread 66.1%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 54, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (9.89%), QTUM (1.67%), JEDI (0.74%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[BA]], [[LMT]], [[NOC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.41 | 49.88% | 3.21 | 1.1189 | 3.37% | 0.3042 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LMT]], [[NOC]]

### PRO Anomalies
- **[medium] `options_skew_extreme`:** RTX 25-delta skew flattened to the 3rd percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `volume_drop_anomaly`:** RTX shows unusual volume drop: 1.68M vs 4.27M average (0.4x normal), indicating decreased interest or consolidation phase
- **[high] `company_kpi_trend`:** RTX: Free Cash Flow down 47.4% year over year, Q3 2025 to Q3 2026 (unfavorable)
<!-- STAGE5_END -->
