---
ticker: MDB
name: "MongoDB, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 82.54
quant_composite_score: 91.27
market_cap: 20939573846.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 48.26
s5_dtc: 2.34
s5_pc_vol: 0.567
s5_em_5d_pct: 8.39
s5_div: -0.057
s5_wc_mat: 0.567
s5_updated: "2026-12-10"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/filing_risk
wiki_state_hash: 3481c6b0f2d7cffc86d8990ba6e84cb985d5e0f7186e9b8995a0e4fbc9255724
---

# MongoDB, Inc. (MDB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 82.54 / 91.27 |
| Market Cap | $20.94B (Sweet Spot $2B-$80B: Yes) |
| Price | 260.09 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 1.052 / 0.054 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6046 / 0.9521 / 0.635 |
| Primary 0.45d Spread / OI / DTE | 16.15% / 433 / 36 |
| 25d Skew Norm / 5d Delta | 0.0286 / -0.1023 |
| 25d Call Wing (Spread / OI) | 17.18% / 1020.0 |
| 25d Put Wing (Spread / OI) | 66.67% / 672.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-01 (days: -9, tag: POST_EARNINGS_DRIFT)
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
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ESTC]], [[SNOW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 48.26% | 2.34 | 0.5672 | 8.39% | -0.0568 | 0.567 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** MDB sentiment reads bullish (0.50) while the share price fell 3.5% on Dec 9
- **[medium] `analyst_reaction`:** After the Dec 1 print (after close), 7 of 35 covering firms moved in the five sessions that followed: 4 published a price target (B of A Securities's Koji Ikeda to $450, Citizens's Patrick Walravens to $519, 2 others), 3 lowered their target (Bernstein's Firoz Valliji to $464, Needham's Mike Cikos to $390, one other). 28 firms have not published since.
- **[medium] `analyst_target_divergence`:** Analyst mean target $411.48 was 52% above MDB's recorded price of $270.65 (36 analysts)

### SEC Item 1A Risk Diff (10-Q 2026-12-01, mat=0.567)
- [ADDED] •We rely on the performance of highly skilled personnel, including senior management and our engineering, professional services, sales and technology professionals; if we are unable to retain or motiv
- [MODIFIED] •If we or our third-party service providers experience a security breach or other security incident, or unauthorized access to personal, proprietary, confidential or other sensitive data is otherwise 

### Active Narratives
- MongoDB Beats Q3 Estimates, Raises FY27 Guidance as Atlas Growth Slows *(sent=-0.02631578947368421)*
- Salesforce Heads Into Dec. 2 Earnings With Options Pricing a Move of About 11% as Analysts Trim Targets *(sent=0.06451612903225806)*
<!-- STAGE5_END -->
