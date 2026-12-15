---
ticker: MDB
name: "MongoDB, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 86.65
quant_composite_score: 93.33
market_cap: 20310798915.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "A_PLUS_LONG"
s5_d30: 31.9
s5_sv_pct: 40.2
s5_dtc: 2.34
s5_pc_vol: 0.631
s5_em_5d_pct: 8.39
s5_div: -0.286
s5_wc_mat: 0.567
s5_updated: "2026-12-15"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
- action/a_plus_long
- signal/early_inst_bull
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 56684a2f4ceda806d121ea5fd4068f1d164b689351fe097294568f7870ccf1ba
---

# MongoDB, Inc. (MDB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 86.65 / 93.33 |
| Market Cap | $20.31B (Sweet Spot $2B-$80B: Yes) |
| Price | 252.28 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 1.229 / 0.108 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5876 / 0.9588 / 0.613 |
| Primary 0.45d Spread / OI / DTE | 3.35% / 523 / 31 |
| 25d Skew Norm / 5d Delta | 0.1043 / 0.0757 |
| 25d Call Wing (Spread / OI) | 4.32% / 637.0 |
| 25d Put Wing (Spread / OI) | 3.72% / 664.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-01 (days: -14, tag: POST_EARNINGS_DRIFT)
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
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `A_PLUS_LONG` | **Signal Hubs:** [[HUB_SIGNAL_A_PLUS_LONG]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ESTC]], [[SNOW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 31.9 | 40.2% | 2.34 | 0.6309 | 8.39% | -0.2856 | 0.567 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $409.81 was 59% above MDB's recorded price of $257.37 (37 analysts)
- **[medium] `options_skew_extreme`:** MDB 25-delta skew flattened to the 1st percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `price_sentiment_divergence`:** MDB price up 2.0% with significantly lower volume (0 vs 2.53M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-12-01, mat=0.567)
- [ADDED] •We rely on the performance of highly skilled personnel, including senior management and our engineering, professional services, sales and technology professionals; if we are unable to retain or motiv
- [MODIFIED] •If we or our third-party service providers experience a security breach or other security incident, or unauthorized access to personal, proprietary, confidential or other sensitive data is otherwise 

### Active Narratives
- MongoDB Beats Q3 Estimates, Raises FY27 Guidance as Atlas Growth Slows *(sent=-0.02631578947368421)*
- Salesforce Heads Into Dec. 2 Earnings With Options Pricing a Move of About 11% as Analysts Trim Targets *(sent=0.06451612903225806)*
<!-- STAGE5_END -->
