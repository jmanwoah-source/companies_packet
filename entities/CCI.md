---
ticker: CCI
name: "Crown Castle Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -56.04
quant_composite_score: 21.98
market_cap: 38306071446.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 44.96
s5_dtc: 2.86
s5_pc_vol: 0.222
s5_em_5d_pct: 3.71
s5_div: 0.087
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: a1f41b693391c8f02041360f0bae46e48a15086c0ec52739eac9080a3c7ddeaf
---

# Crown Castle Inc. (CCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -56.04 / 21.98 |
| Market Cap | $38.31B (Sweet Spot $2B-$80B: Yes) |
| Price | 90.03 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.164 / 0.702 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2886 / 0.2140 / 1.349 |
| Primary 0.45d Spread / OI / DTE | 21.05% / 358 / 57 |
| 25d Skew Norm / 5d Delta | 0.0267 / 0.0549 |
| 25d Call Wing (Spread / OI) | 22.22% / 377.0 |
| 25d Put Wing (Spread / OI) | 29.51% / 69.0 |
| Risk Note |  | convexity_gate: spread 21.1% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 41, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (11.41%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[AMT]], [[SBAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 44.96% | 2.86 | 0.2224 | 3.71% | 0.0875 | 0.0 |

### PRO Anomalies
- **[medium] `options_oi_wall_concentration`:** CCI has a large call open-interest wall at the $85 strike for 2027-01-15: 15,539 contracts, 34% of all call open interest. Large walls often act as reference levels into expiry.
- **[medium] `price_sentiment_divergence`:** CCI price up 2.2% with significantly lower volume (0 vs 2.89M average, 0.0x), weak move that may not be sustainable
- **[medium] `options_skew_extreme`:** CCI 25-delta skew flattened to the 4th percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
<!-- STAGE5_END -->
