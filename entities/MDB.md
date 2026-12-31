---
ticker: MDB
name: "MongoDB, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 83.51
quant_composite_score: 91.75
market_cap: 22712381013.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "A_PLUS_LONG"
s5_d30: 48.61
s5_sv_pct: 38.71
s5_dtc: 1.0
s5_pc_vol: 1.288
s5_em_5d_pct: 7.29
s5_div: -0.272
s5_wc_mat: 0.567
s5_updated: "2026-12-31"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/a_plus_long
- signal/early_inst_bull
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: dc64df10e32701593bda15610d428eaada8f4210e56e663654cde53c6320b97f
---

# MongoDB, Inc. (MDB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 83.51 / 91.75 |
| Market Cap | $22.71B (Sweet Spot $2B-$80B: Yes) |
| Price | 282.11 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.073 / 0.050 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5532 / 0.8530 / 0.648 |
| Primary 0.45d Spread / OI / DTE | 42.24% / 271 / 50 |
| 25d Skew Norm / 5d Delta | 0.1189 / N/A |
| 25d Call Wing (Spread / OI) | 59.59% / 191.0 |
| 25d Put Wing (Spread / OI) | 15.89% / 504.0 |
| Risk Note |  | convexity_gate: spread 42.2% |

## Catalyst & Constituent ETFs

- Earnings: 2027-03-01 (days: 60, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.16%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 25% / -2.0 |
| 10-K Corpus / Degraded | 10313 chars / No |
| Primary Risk | Thin short wing and low liquidity increase execution risk, but fundamentals are fortress-grade with accelerating growth and no dilution/churn traps. |
| Tribunal Summary | Thesis holds: Strong balance sheet, accelerating revenue, AI tailwinds. Risk is purely structural (liquidity/wing thinness) and valuation sensitivity, not fundamental deterioration. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `A_PLUS_LONG` | **Signal Hubs:** [[HUB_SIGNAL_A_PLUS_LONG]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ESTC]], [[SNOW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 48.61 | 38.71% | 1.0 | 1.2878 | 7.29% | -0.2722 | 0.567 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $406.84 was 42% above MDB's recorded price of $285.37 (37 analysts)
- **[medium] `sentiment_price_divergence`:** MDB sentiment reads bearish (-0.33) while the share price rose 2.0% on Dec 30
- **[medium] `price_sentiment_divergence`:** MDB price up 2.0% with lower than average volume (990.08K vs 1.38M average, 0.7x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-12-01, mat=0.567)
- [ADDED] •We rely on the performance of highly skilled personnel, including senior management and our engineering, professional services, sales and technology professionals; if we are unable to retain or motiv
- [MODIFIED] •If we or our third-party service providers experience a security breach or other security incident, or unauthorized access to personal, proprietary, confidential or other sensitive data is otherwise 

### Active Narratives
- MongoDB Beats Q3 Estimates, Raises FY27 Guidance as Atlas Growth Slows *(sent=-0.02631578947368421)*
- Salesforce Heads Into Dec. 2 Earnings With Options Pricing a Move of About 11% as Analysts Trim Targets *(sent=0.06451612903225806)*
<!-- STAGE5_END -->
