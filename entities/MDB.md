---
ticker: MDB
name: "MongoDB, Inc."
pillar: NEXTGEN_COMPUTE
tier: GOLDEN
net_score: 92.69
quant_composite_score: 96.34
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
s5_d30: -6.72
s5_sv_pct: 40.12
s5_dtc: 2.29
s5_pc_vol: 0.587
s5_em_5d_pct: 8.25
s5_div: 0.015
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/golden
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: ea732b1aebb6dc15cfe8825b7a1e45d26bb99e646288006640b69b125dba06a4
---

# MongoDB, Inc. (MDB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 92.69 / 96.34 |
| Market Cap | $20.94B (Sweet Spot $2B-$80B: Yes) |
| Price | 260.09 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.488 / 0.098 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5996 / 0.9635 / 0.622 |
| Primary 0.45d Spread / OI / DTE | 51.76% / 1 / 46 |
| 25d Skew Norm / 5d Delta | 0.0762 / 0.0332 |
| 25d Call Wing (Spread / OI) | 77.78% / 1.0 |
| 25d Put Wing (Spread / OI) | 81.68% / 4.0 |
| Risk Note |  | convexity_gate: spread 51.8%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-01 (days: -6, tag: POST_EARNINGS_DRIFT)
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
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ESTC]], [[SNOW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -6.72 | 40.12% | 2.29 | 0.5871 | 8.25% | 0.0151 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SNOW]]

### PRO Anomalies
- **[high] `analyst_rating_acceleration`:** 5 analyst rating actions on MDB in the last 7 days (reiterating only)
- **[medium] `analyst_target_divergence`:** Analyst mean target $416.48 was 60% above MDB's recorded price of $260.09 (36 analysts)
- **[high] `mentions_3std_deviation`:** MDB Mentions is significantly above, 6.5 standard deviations above baseline (current: 169.00, baseline: 19.41)

### SEC Item 1A Risk Diff (10-Q 2026-12-01, mat=0.567)
- [ADDED] •We rely on the performance of highly skilled personnel, including senior management and our engineering, professional services, sales and technology professionals; if we are unable to retain or motiv
- [MODIFIED] •If we or our third-party service providers experience a security breach or other security incident, or unauthorized access to personal, proprietary, confidential or other sensitive data is otherwise 

### Active Narratives
- MongoDB Beats Q3 Estimates, Raises FY27 Guidance as Atlas Growth Slows *(sent=-0.02631578947368421)*
- Salesforce Heads Into Dec. 2 Earnings With Options Pricing a Move of About 11% as Analysts Trim Targets *(sent=0.06451612903225806)*
<!-- STAGE5_END -->
