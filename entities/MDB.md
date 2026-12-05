---
ticker: MDB
name: "MongoDB, Inc."
pillar: NEXTGEN_COMPUTE
tier: GOLDEN
net_score: 93.52
quant_composite_score: 96.76
market_cap: 20939573846.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -15.48
s5_sv_pct: 34.86
s5_dtc: 2.29
s5_pc_vol: 0.673
s5_em_5d_pct: 8.39
s5_div: 0.089
s5_wc_mat: null
s5_updated: "2026-12-04"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/golden
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 790ef6232125119cd4717d30d98da087fb4624b54e4f4767bae45e28fcd785be
---

# MongoDB, Inc. (MDB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 93.52 / 96.76 |
| Market Cap | $20.94B (Sweet Spot $2B-$80B: Yes) |
| Price | 260.09 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.488 / 0.044 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5583 / 0.9923 / 0.563 |
| Primary 0.45d Spread / OI / DTE | 23.92% / 0 / 49 |
| 25d Skew Norm / 5d Delta | 0.1309 / -0.0167 |
| 25d Call Wing (Spread / OI) | 70.92% / 1.0 |
| 25d Put Wing (Spread / OI) | 51.55% / 3.0 |
| Risk Note |  | convexity_gate: spread 23.9%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-01 (days: -4, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: QTUM (0.98%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 25% / -2.0 |
| 10-K Corpus / Degraded | 10313 chars / No |
| Primary Risk | Thin short wing and low liquidity increase execution risk, but fundamentals are fortress-grade with accelerating growth and no dilution/churn traps. |
| Tribunal Summary | Thesis holds: Strong balance sheet, accelerating revenue, AI tailwinds. Risk is purely structural (liquidity/wing thinness) and valuation sensitivity, not fundamental deterioration. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ESTC]], [[SNOW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -15.48 | 34.86% | 2.29 | 0.6728 | 8.39% | 0.0893 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ESTC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $417.86 was 60% above MDB's $260.02 price on Dec 4 (36 analysts)
- **[high] `mentions_3std_deviation`:** MDB Mentions is significantly above, 6.5 standard deviations above baseline (current: 169.00, baseline: 19.41)
- **[high] `mention_anomaly`:** MDB experiencing extreme mention volume spike: 169 mentions (4.1σ above its recent baseline)

### Active Narratives
- MongoDB Beats Q3 Estimates, Raises FY27 Guidance as Atlas Growth Slows *(sent=-0.02631578947368421)*
- Salesforce Heads Into Dec. 2 Earnings With Options Pricing a Move of About 11% as Analysts Trim Targets *(sent=0.06451612903225806)*
<!-- STAGE5_END -->
