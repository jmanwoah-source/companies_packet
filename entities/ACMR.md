---
ticker: ACMR
name: "ACM Research, Inc."
pillar: SEMI_SUBSYSTEMS
tier: EMERGING_EDGE
net_score: 58.35
quant_composite_score: 79.17
market_cap: 2823140177.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -49.93
s5_sv_pct: 30.98
s5_dtc: 2.1
s5_pc_vol: 1.036
s5_em_5d_pct: 11.55
s5_div: -0.107
s5_wc_mat: 0.0
s5_updated: "2026-12-04"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 20ce5b906fb18b0f151b2677178bdab3109637b8793cf67ec3e7bd7e83d69c0a
---

# ACM Research, Inc. (ACMR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 58.35 / 79.17 |
| Market Cap | $2.82B (Sweet Spot $2B-$80B: Yes) |
| Price | 43.42 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.951 / 0.384 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8261 / 1.2613 / 0.655 |
| Primary 0.45d Spread / OI / DTE | 51.09% / 0 / 49 |
| 25d Skew Norm / 5d Delta | 0.0648 / -0.1110 |
| 25d Call Wing (Spread / OI) | 89.23% / 0.0 |
| 25d Put Wing (Spread / OI) | 61.22% / 0.0 |
| Risk Note |  | convexity_gate: spread 51.1%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ACLS]], [[AEHR]], [[LRCX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -49.93 | 30.98% | 2.1 | 1.0355 | 11.55% | -0.107 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LRCX]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $98.60 was 114% above ACMR's $45.95 price on Dec 4 (10 analysts)
- **[medium] `price_sentiment_divergence`:** ACMR price down 4.4% with lower than average volume (736.37K vs 1.31M average, 0.6x), weak move that may not be sustainable
- **[medium] `options_skew_extreme`:** ACMR 25-delta skew steepened to the 99th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
