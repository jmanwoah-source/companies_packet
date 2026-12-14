---
ticker: MDB
name: "MongoDB, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 87.2
quant_composite_score: 93.6
market_cap: 20310798915.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -14.45
s5_sv_pct: 48.67
s5_dtc: 2.34
s5_pc_vol: 0.615
s5_em_5d_pct: 8.25
s5_div: -0.208
s5_wc_mat: 0.567
s5_updated: "2026-12-14"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
wiki_state_hash: a51a71f4562b7c6e6a9df1959eac101b3132d8b38136596580bc12fab8675369
---

# MongoDB, Inc. (MDB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 87.20 / 93.60 |
| Market Cap | $20.31B (Sweet Spot $2B-$80B: Yes) |
| Price | 252.28 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.192 / 0.052 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6335 / 0.9507 / 0.666 |
| Primary 0.45d Spread / OI / DTE | 23.39% / 496 / 32 |
| 25d Skew Norm / 5d Delta | 0.0336 / -0.0657 |
| 25d Call Wing (Spread / OI) | 44.76% / 622.0 |
| 25d Put Wing (Spread / OI) | 66.67% / 665.0 |
| Risk Note |  | convexity_gate: spread 23.4% |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-01 (days: -13, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: QTUM (1.06%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 25% / -2.0 |
| 10-K Corpus / Degraded | 10313 chars / No |
| Primary Risk | Thin short wing and low liquidity increase execution risk, but fundamentals are fortress-grade with accelerating growth and no dilution/churn traps. |
| Tribunal Summary | Thesis holds: Strong balance sheet, accelerating revenue, AI tailwinds. Risk is purely structural (liquidity/wing thinness) and valuation sensitivity, not fundamental deterioration. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ESTC]], [[SNOW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -14.45 | 48.67% | 2.34 | 0.6148 | 8.25% | -0.2078 | 0.567 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $409.81 was 62% above MDB's recorded price of $252.28 (37 analysts)
- **[medium] `sentiment_price_divergence`:** MDB sentiment reads bullish (0.38) while the share price fell 3.9% on Dec 10
- **[medium] `price_sentiment_divergence`:** MDB price down 3.9% with lower than average volume (1.83M vs 2.44M average, 0.7x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-12-01, mat=0.567)
- [ADDED] •We rely on the performance of highly skilled personnel, including senior management and our engineering, professional services, sales and technology professionals; if we are unable to retain or motiv
- [MODIFIED] •If we or our third-party service providers experience a security breach or other security incident, or unauthorized access to personal, proprietary, confidential or other sensitive data is otherwise 

### Active Narratives
- MongoDB Beats Q3 Estimates, Raises FY27 Guidance as Atlas Growth Slows *(sent=-0.02631578947368421)*
- Salesforce Heads Into Dec. 2 Earnings With Options Pricing a Move of About 11% as Analysts Trim Targets *(sent=0.06451612903225806)*
<!-- STAGE5_END -->
