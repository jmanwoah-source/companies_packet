---
ticker: CIEN
name: "Ciena Corporation"
pillar: AI_INFRA
tier: EMERGING_EDGE
net_score: 55.95
quant_composite_score: 77.98
market_cap: 36385231345.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -0.04
s5_sv_pct: 42.0
s5_dtc: 1.28
s5_pc_vol: 1.016
s5_em_5d_pct: 13.47
s5_div: 0.193
s5_wc_mat: 0.0
s5_updated: "2026-12-01"
tags:
- pillar/ai_infra
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: e1ffec34b7b2065617478dec2df34652d250fdb62eda4017fec4cf884e194bda
---

# Ciena Corporation (CIEN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 55.95 / 77.98 |
| Market Cap | $36.39B (Sweet Spot $2B-$80B: Yes) |
| Price | 256.58 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.869 / 0.332 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9151 / 1.3214 / 0.693 |
| Primary 0.45d Spread / OI / DTE | 25.22% / 209 / 45 |
| 25d Skew Norm / 5d Delta | 0.0727 / N/A |
| 25d Call Wing (Spread / OI) | 51.12% / 100.0 |
| 25d Put Wing (Spread / OI) | 43.31% / 291.0 |
| Risk Note |  | convexity_gate: spread 25.2% |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-10 (days: 9, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ANET]], [[NOK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -0.04 | 42.0% | 1.28 | 1.0157 | 13.47% | 0.1931 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ANET]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $489.74 sits 77% above current price $276.41 for CIEN (20 analysts)
- **[medium] `options_skew_extreme`:** CIEN 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `sentiment_price_divergence`:** CIEN sentiment reads bearish (-0.50) while the share price rose 5.7% on Nov 27
<!-- STAGE5_END -->
