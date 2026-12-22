---
ticker: MDB
name: "MongoDB, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 84.02
quant_composite_score: 92.01
market_cap: 21768010983.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -37.05
s5_sv_pct: 53.1
s5_dtc: 2.34
s5_pc_vol: 0.606
s5_em_5d_pct: 7.56
s5_div: -0.181
s5_wc_mat: 0.567
s5_updated: "2026-12-18"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 9a1da0e04a9f4ec7e835d9c29d100cb4b2ac4496bed859f254d7e6ed3e35be74
---

# MongoDB, Inc. (MDB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 84.02 / 92.01 |
| Market Cap | $21.77B (Sweet Spot $2B-$80B: Yes) |
| Price | 270.38 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.089 / 0.050 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4792 / 0.9313 / 0.515 |
| Primary 0.45d Spread / OI / DTE | 28.01% / 274 / 59 |
| 25d Skew Norm / 5d Delta | 0.0674 / -0.0207 |
| 25d Call Wing (Spread / OI) | 14.45% / 219.0 |
| 25d Put Wing (Spread / OI) | 34.02% / 492.0 |
| Risk Note |  | convexity_gate: spread 28.0% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (1.04%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 25% / -2.0 |
| 10-K Corpus / Degraded | 10313 chars / No |
| Primary Risk | Thin short wing and low liquidity increase execution risk, but fundamentals are fortress-grade with accelerating growth and no dilution/churn traps. |
| Tribunal Summary | Thesis holds: Strong balance sheet, accelerating revenue, AI tailwinds. Risk is purely structural (liquidity/wing thinness) and valuation sensitivity, not fundamental deterioration. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ESTC]], [[SNOW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -37.05 | 53.1% | 2.34 | 0.6062 | 7.56% | -0.1814 | 0.567 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $406.84 was 50% above MDB's recorded price of $269.76 (37 analysts)
- **[medium] `trending_stock_bullish`:** MDB is trending bullish with a 4.1% price move and positive sentiment shift
- **[medium] `price_sentiment_divergence`:** MDB price up 4.1% with lower than average volume (1.68M vs 2.55M average, 0.7x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-12-01, mat=0.567)
- [ADDED] •We rely on the performance of highly skilled personnel, including senior management and our engineering, professional services, sales and technology professionals; if we are unable to retain or motiv
- [MODIFIED] •If we or our third-party service providers experience a security breach or other security incident, or unauthorized access to personal, proprietary, confidential or other sensitive data is otherwise 

### Active Narratives
- MongoDB Beats Q3 Estimates, Raises FY27 Guidance as Atlas Growth Slows *(sent=-0.02631578947368421)*
- Salesforce Heads Into Dec. 2 Earnings With Options Pricing a Move of About 11% as Analysts Trim Targets *(sent=0.06451612903225806)*
<!-- STAGE5_END -->
